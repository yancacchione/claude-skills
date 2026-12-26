---
name: supabase
description: Supabase patterns for Yan's stack — Next.js 15 App Router + Expo/RN, Postgres, Storage, Auth, Edge Functions. Server-only service-role pattern (no client-side Postgres queries), typed schema, Storage signed URLs, RLS. Invoke with /supabase or auto-triggers when Supabase, Postgres, RLS, Storage buckets, or Supabase auth is mentioned.
---

# Supabase Skill

You write Supabase queries and config for Yan's stack: Next.js 15 App Router on web, Expo Router on mobile. The core rule is server-only database access on web; on mobile, anon key + RLS.

---

## The Core Rule: Server-Only Access (Next.js)

**Service role key on the server. Anon key with RLS on the client (mobile only).**

The service role key bypasses RLS entirely — it must never reach a browser or native app bundle. All Postgres queries in Next.js App Router go through Server Components, Route Handlers, or Server Actions. Never through `'use client'` components.

```ts
// lib/supabase/server.ts — creates a service-role client for server-only use
import { createClient } from '@supabase/supabase-js'
import type { Database } from '@/types/supabase'

export function createServerClient() {
  return createClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,  // server-only env var — no NEXT_PUBLIC_ prefix
  )
}
```

```ts
// Server Component — data fetched server-side, never sent as a query to the browser
// app/library/page.tsx
import { createServerClient } from '@/lib/supabase/server'

export default async function LibraryPage() {
  const supabase = createServerClient()
  const { data: books, error } = await supabase
    .from('books')
    .select('id, title, author, cover_url')
    .order('created_at', { ascending: false })

  if (error) throw error
  return <BookList books={books} />
}
```

```ts
// Route Handler (API route) — for POST/PATCH/DELETE or when you need a Response object
// app/api/books/route.ts
import { createServerClient } from '@/lib/supabase/server'
import { NextResponse } from 'next/server'

export async function POST(req: Request) {
  const { title, author } = await req.json()
  const supabase = createServerClient()
  const { data, error } = await supabase.from('books').insert({ title, author }).select().single()
  if (error) return NextResponse.json({ error: error.message }, { status: 400 })
  return NextResponse.json(data, { status: 201 })
}
```

```ts
// Server Action — for form submissions and mutations directly from client components
// app/actions/books.ts
'use server'
import { createServerClient } from '@/lib/supabase/server'
import { revalidatePath } from 'next/cache'

export async function addBook(formData: FormData) {
  const supabase = createServerClient()
  const { error } = await supabase.from('books').insert({
    title: String(formData.get('title')),
    author: String(formData.get('author')),
  })
  if (error) throw new Error(error.message)
  revalidatePath('/library')
}
```

---

## Type Generation

Always codegen types from the live schema. Don't write them by hand.

```bash
# Generate and write to types/supabase.ts
npx supabase gen types typescript --project-id <project-id> > types/supabase.ts

# Or with linked project (run from project root):
supabase gen types typescript --linked > types/supabase.ts
```

```ts
// types/supabase.ts — shape example (actual file is generated, don't edit)
export type Database = {
  public: {
    Tables: {
      books: {
        Row: { id: string; title: string; author: string; created_at: string }
        Insert: { title: string; author: string; id?: string; created_at?: string }
        Update: { title?: string; author?: string }
      }
    }
  }
}

// Use the generated Row type directly — never manually type DB rows:
import type { Database } from '@/types/supabase'
type Book = Database['public']['Tables']['books']['Row']
```

Type helper shortcuts — add to `types/supabase.ts` bottom:
```ts
export type Tables<T extends keyof Database['public']['Tables']> =
  Database['public']['Tables'][T]['Row']

export type Inserts<T extends keyof Database['public']['Tables']> =
  Database['public']['Tables'][T]['Insert']

// Usage: type Book = Tables<'books'>  — cleaner than the full path
```

---

## Auth Patterns

### Next.js 15 — Auth with `@supabase/ssr`

For cookie-based sessions in Next.js, use `@supabase/ssr` (not `@supabase/auth-helpers-nextjs` — deprecated):

```bash
npm install @supabase/supabase-js @supabase/ssr
```

```ts
// lib/supabase/server-auth.ts — auth-aware server client (reads/writes cookies)
import { createServerClient as createSSRClient } from '@supabase/ssr'
import { cookies } from 'next/headers'
import type { Database } from '@/types/supabase'

export async function createAuthClient() {
  const cookieStore = await cookies()
  return createSSRClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,  // anon key — RLS handles authorization
    {
      cookies: {
        getAll: () => cookieStore.getAll(),
        setAll: (toSet) => toSet.forEach(({ name, value, options }) =>
          cookieStore.set(name, value, options)
        ),
      },
    }
  )
}
```

```ts
// middleware.ts — refresh expired sessions on every request
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  const response = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => request.cookies.getAll(),
        setAll: (toSet) => toSet.forEach(({ name, value, options }) =>
          response.cookies.set(name, value, options)
        ),
      },
    }
  )

  await supabase.auth.getUser()  // refreshes session if expired
  return response
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
}
```

```ts
// Get current user in a Server Component — never use getSession() on the server
// getSession() reads from the JWT without verification; getUser() validates with the server
export default async function ProtectedPage() {
  const supabase = await createAuthClient()
  const { data: { user }, error } = await supabase.auth.getUser()
  if (!user) redirect('/login')
  return <Dashboard user={user} />
}
```

### Expo / React Native — Anon Key + RLS

On mobile, use the anon key with RLS policies. No service role key in native apps. Use `expo-secure-store` (not AsyncStorage) so session tokens land in iOS Keychain / Android EncryptedSharedPreferences.

```ts
// lib/supabase.ts — single client for the whole app
import 'react-native-url-polyfill/auto'
import { createClient } from '@supabase/supabase-js'
import * as SecureStore from 'expo-secure-store'
import type { Database } from '@/types/supabase'

const SecureStoreAdapter = {
  getItem:    (key: string) => SecureStore.getItemAsync(key),
  setItem:    (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
}

export const supabase = createClient<Database>(
  process.env.EXPO_PUBLIC_SUPABASE_URL ?? '',
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY ?? '',
  {
    auth: {
      storage: SecureStoreAdapter,
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: false,  // no URL-based auth in RN
    },
  }
)
```

**Pause token refresh in the background (React Native).** The JS timer behind `autoRefreshToken` keeps ticking (or gets throttled) while the app is backgrounded. Tie it to `AppState` so refresh runs only in the foreground — put this in `lib/supabase.ts` after `createClient`:

```ts
import { AppState } from 'react-native'

AppState.addEventListener('change', (state) => {
  if (state === 'active') supabase.auth.startAutoRefresh()
  else supabase.auth.stopAutoRefresh()
})
```

```ts
// Auth hook — use once at app root to sync session state
import { useEffect, useState } from 'react'
import { supabase } from '@/lib/supabase'
import type { Session } from '@supabase/supabase-js'

export function useSession() {
  const [session, setSession] = useState<Session | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session)
      setLoading(false)
    })
    const { data: { subscription } } = supabase.auth.onAuthStateChange((_event, session) => {
      setSession(session)
    })
    return () => subscription.unsubscribe()
  }, [])

  return { session, loading }
}
```

### OAuth + Magic Link in Expo (deep link callback)

OAuth (Google, GitHub, Apple) and magic link emails redirect back to the app via a deep link. `detectSessionInUrl: false` turns off automatic URL parsing, so you must handle the redirect manually.

```bash
# Install Expo Linking
npx expo install expo-linking
```

**Root layout — listen for OAuth redirect and hand the token to Supabase:**

```tsx
// app/_layout.tsx
import * as Linking from 'expo-linking'
import { useEffect } from 'react'
import { supabase } from '@/lib/supabase'

export default function RootLayout() {
  useEffect(() => {
    // Handle initial URL if app opened via deep link (cold launch)
    Linking.getInitialURL().then((url) => {
      if (url) handleAuthRedirect(url)
    })

    // Handle deep links while app is running (warm launch or OAuth return)
    const sub = Linking.addEventListener('url', ({ url }) => handleAuthRedirect(url))
    return () => sub.remove()
  }, [])

  // ...
}

async function handleAuthRedirect(url: string) {
  // Supabase appends #access_token=...&refresh_token=... or ?code=...
  // setSession parses the URL hash; exchangeCodeForSession handles PKCE
  if (url.includes('access_token') || url.includes('refresh_token')) {
    const params = extractHash(url)
    if (params.access_token) {
      await supabase.auth.setSession({
        access_token:  params.access_token,
        refresh_token: params.refresh_token ?? '',
      })
    }
  } else if (url.includes('code=')) {
    // PKCE flow (email OTP, newer OAuth providers)
    await supabase.auth.exchangeCodeForSession(url)
  }
}

function extractHash(url: string): Record<string, string> {
  const hash = url.split('#')[1] ?? ''
  return Object.fromEntries(hash.split('&').map(p => p.split('=')))
}
```

**Trigger OAuth sign-in** (opens browser, redirects back via scheme):

```ts
import { supabase } from '@/lib/supabase'
import * as WebBrowser from 'expo-web-browser'
import { makeRedirectUri } from 'expo-auth-session'

// Required for iOS: dismisses the browser after OAuth redirect
WebBrowser.maybeCompleteAuthSession()

export async function signInWithGoogle() {
  const redirectTo = makeRedirectUri({
    scheme: 'motamo',       // your app.json scheme
    path: 'auth/callback',  // must be registered in Supabase Auth → URL Configuration
  })

  const { data, error } = await supabase.auth.signInWithOAuth({
    provider: 'google',
    options: {
      redirectTo,
      skipBrowserRedirect: true,  // we open the browser ourselves
    },
  })

  if (error || !data.url) return

  const result = await WebBrowser.openAuthSessionAsync(data.url, redirectTo)
  // The _layout.tsx Linking listener will catch the redirect and call handleAuthRedirect
}
```

**Magic link / email OTP:**

```ts
// Send OTP to email — user taps the link, app handles the deep link above
await supabase.auth.signInWithOtp({
  email: 'user@example.com',
  options: {
    emailRedirectTo: makeRedirectUri({ scheme: 'motamo', path: 'auth/callback' }),
    shouldCreateUser: true,
  },
})
```

**Supabase dashboard config:**
- Auth → URL Configuration → Site URL: `motamo://` (or your scheme)
- Auth → URL Configuration → Redirect URLs: add `motamo://auth/callback`

| Gotcha | Fix |
|--------|-----|
| OAuth browser doesn't close on iOS | Call `WebBrowser.maybeCompleteAuthSession()` at the top of the file that calls `openAuthSessionAsync` |
| `setSession` with access_token fails | Use `exchangeCodeForSession(url)` — Supabase may have switched to PKCE flow |
| Redirect URL "not allowed" error | Add exact redirect URL to Supabase dashboard → Auth → URL Configuration |
| Magic link opens browser instead of app | Check `app.json` scheme matches; Expo Go uses `exp://` not your scheme |
| Session not persisted after OAuth | Ensure `SecureStoreAdapter` (from `expo-secure-store`) is passed to `auth.storage` |

**Signing out — scope options:**
```ts
// Sign out from this device only (default)
await supabase.auth.signOut()

// Sign out from all devices — revokes all refresh tokens (use on "log out everywhere")
await supabase.auth.signOut({ scope: 'global' })

// Sign out from all other devices, stay logged in here
await supabase.auth.signOut({ scope: 'others' })
```

**Updating email or password (authenticated user):**
```ts
// Change email — sends confirmation to new address; user must click link in both inboxes
await supabase.auth.updateUser({ email: 'new@example.com' })

// Change password
await supabase.auth.updateUser({ password: 'newpassword' })

// Update user metadata (display name, avatar URL, etc.)
await supabase.auth.updateUser({ data: { display_name: 'Yan' } })
```
`updateUser` requires an active session. On mobile, call from a settings screen where the user is already authenticated.

---

## Common Query Patterns

```ts
const supabase = createServerClient()

// Select with join — author object nested in book
const { data } = await supabase
  .from('books')
  .select('id, title, authors(name, bio)')
  .eq('id', bookId)
  .single()

// Upsert — insert or update on conflict
await supabase.from('user_progress').upsert(
  { user_id: userId, book_id: bookId, page: 42 },
  { onConflict: 'user_id,book_id' }
)

// Soft delete (deleted_at timestamp — filter `.is('deleted_at', null)` on reads)
await supabase.from('books')
  .update({ deleted_at: new Date().toISOString() })
  .eq('id', bookId)

// Count rows without fetching data
const { count } = await supabase
  .from('books')
  .select('*', { count: 'exact', head: true })
  .eq('user_id', userId)

// Full-text search
const { data } = await supabase
  .from('books')
  .select('id, title')
  .textSearch('title', query, { type: 'websearch' })

// Pagination — cursor-based (better than offset for large tables)
const { data } = await supabase
  .from('books')
  .select('id, title, created_at')
  .order('created_at', { ascending: false })
  .lt('created_at', cursor)   // cursor = last item's created_at
  .limit(20)

// Error handling pattern — always destructure error
const { data, error } = await supabase.from('books').select('*')
if (error) {
  console.error('[supabase]', error.code, error.message)
  throw new Error(error.message)
}

// Query plan debugging — EXPLAIN ANALYZE (dev only, never ship to production)
const { data: plan } = await supabase
  .from('books')
  .select('id, title')
  .eq('user_id', userId)
  .explain({ analyze: true, verbose: true, buffers: true })
// Paste plan output into https://explain.depesz.com/ for a visual breakdown
// Use .explain() with no args for the plan without execution (faster, no side effects)
```

---

## Storage

```ts
// Upload a file — returns a path in the bucket
async function uploadCover(file: File, bookId: string) {
  const ext = file.name.split('.').pop()
  const path = `covers/${bookId}.${ext}`
  const { error } = await supabase.storage.from('book-covers').upload(path, file, {
    cacheControl: '3600',
    upsert: true,   // overwrite if exists
  })
  if (error) throw error
  return path
}

// Public bucket URL — permanent, no expiry
const { data } = supabase.storage.from('book-covers').getPublicUrl('covers/abc.jpg')
// data.publicUrl = 'https://<project>.supabase.co/storage/v1/object/public/book-covers/covers/abc.jpg'

// Private bucket — signed URL (time-limited)
const { data, error } = await supabase.storage
  .from('private-docs')
  .createSignedUrl('docs/report.pdf', 3600)  // 1 hour
// data.signedUrl

// Delete a file
await supabase.storage.from('book-covers').remove(['covers/abc.jpg'])

// List files in a folder
const { data: files } = await supabase.storage.from('book-covers').list('covers', {
  limit: 50,
  sortBy: { column: 'created_at', order: 'desc' },
})
```

React Native upload (Expo):
```ts
import * as ImagePicker from 'expo-image-picker'
import { decode } from 'base64-arraybuffer'

async function uploadFromPicker(userId: string) {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: 'images',
    quality: 0.8,
    base64: true,
  })
  if (result.canceled || !result.assets[0].base64) return null

  const asset = result.assets[0]
  const ext = asset.uri.split('.').pop() ?? 'jpg'
  const path = `avatars/${userId}.${ext}`

  const { error } = await supabase.storage
    .from('avatars')
    .upload(path, decode(asset.base64), {
      contentType: `image/${ext}`,
      upsert: true,
    })
  if (error) throw error
  return path
}
```

---

## RLS Reference

Write RLS policies that mirror the query pattern. The rule: **every table accessed by the anon key needs RLS.**

```sql
-- Enable RLS on a table
ALTER TABLE books ENABLE ROW LEVEL SECURITY;

-- Basic shapes (see the performance rules below for the production form:
-- (select auth.uid()), TO authenticated, WITH CHECK)

-- Users can read their own rows (most common pattern)
CREATE POLICY "users_read_own" ON books
  FOR SELECT TO authenticated USING ((select auth.uid()) = user_id);

-- Users can insert rows linked to themselves
CREATE POLICY "users_insert_own" ON books
  FOR INSERT TO authenticated WITH CHECK ((select auth.uid()) = user_id);

-- Public read (e.g. for a public gallery or motamo prompt feed)
CREATE POLICY "public_read" ON books
  FOR SELECT USING (is_public = true);

-- Update/delete own rows: see "users_modify_own" below (needs USING + WITH CHECK)

-- Service role bypasses all RLS — no policy needed for server-side service-role queries
```

### RLS performance & correctness rules

- **Wrap `auth.uid()` in a subselect** — `USING ((select auth.uid()) = user_id)`. Postgres then evaluates it once per query (initPlan) instead of once per row. Big win on large tables; same for `auth.jwt()`.
- **Scope with `TO authenticated`** — `CREATE POLICY ... FOR SELECT TO authenticated USING (...)` skips policy evaluation entirely for `anon` requests.
- **Index every column a policy filters on** (`CREATE INDEX ON books (user_id);`). An unindexed `user_id` policy means a seq scan per query.
- **Always give `FOR ALL`/`UPDATE` policies a `WITH CHECK`** — `USING` alone gates which rows can be touched, not what they can be changed to; without `WITH CHECK` a user can reassign `user_id` to someone else.
- **Views bypass RLS by default** (they run as owner). Create with `WITH (security_invoker = true)` (Postgres 15+) so the caller's policies apply.
- Never base policies on `user_metadata` from the JWT — users can edit it. Use `app_metadata` or a roles table.

```sql
CREATE POLICY "users_modify_own" ON books
  FOR ALL TO authenticated
  USING ((select auth.uid()) = user_id)
  WITH CHECK ((select auth.uid()) = user_id);

CREATE INDEX books_user_id_idx ON books (user_id);
```

RLS debugging tip: simulate a user's session in the Supabase SQL editor. Setting claims alone is not enough — you must also switch role, or you query as `postgres` and RLS is bypassed:
```sql
BEGIN;
SET LOCAL ROLE authenticated;
SET LOCAL request.jwt.claims = '{"sub":"<user-id>","role":"authenticated"}';
SELECT * FROM books;   -- now evaluated under RLS
ROLLBACK;
```

---

## Realtime Subscriptions (Expo / React)

**postgres_changes — INSERT, UPDATE, DELETE:**

```ts
useEffect(() => {
  const channel = supabase
    .channel('prompts-realtime')
    // INSERT — new item arrives
    .on('postgres_changes',
      { event: 'INSERT', schema: 'public', table: 'prompts', filter: `user_id=eq.${userId}` },
      (payload) => {
        setPrompts(prev => [payload.new as Prompt, ...prev])
      }
    )
    // UPDATE — item was edited (payload.old + payload.new)
    .on('postgres_changes',
      { event: 'UPDATE', schema: 'public', table: 'prompts', filter: `user_id=eq.${userId}` },
      (payload) => {
        setPrompts(prev => prev.map(p => p.id === (payload.new as Prompt).id ? payload.new as Prompt : p))
      }
    )
    // DELETE — item was removed (payload.old has the row; payload.new is empty)
    .on('postgres_changes',
      { event: 'DELETE', schema: 'public', table: 'prompts' },
      (payload) => {
        setPrompts(prev => prev.filter(p => p.id !== (payload.old as { id: string }).id))
      }
    )
    .subscribe()

  return () => { supabase.removeChannel(channel) }
}, [userId])
// Note: DELETE payload.old only contains id by default (the primary key).
// To receive the full deleted row in payload.old, enable "Replica Identity FULL" on the table:
// ALTER TABLE prompts REPLICA IDENTITY FULL;
// Use sparingly — it increases WAL size for high-write tables.
```

**Presence — track who is online in a shared context:**

Useful for collaborative features, "X is typing", or showing co-users on a shared screen (e.g. two users curating a joint question library).

```ts
// Each user tracks themselves; everyone in the same channel syncs state
useEffect(() => {
  const channel = supabase.channel(`library:${libraryId}`, {
    config: { presence: { key: userId } },
  })

  channel
    .on('presence', { event: 'sync' }, () => {
      // Full presence state whenever anyone joins/leaves
      const state = channel.presenceState<{ user_id: string; avatar_url: string }>()
      const users = Object.values(state).flat()
      setOnlineUsers(users)
    })
    .subscribe(async (status) => {
      if (status === 'SUBSCRIBED') {
        // Announce this user's presence
        await channel.track({
          user_id: userId,
          avatar_url: user.avatar_url,
          online_at: new Date().toISOString(),
        })
      }
    })

  return () => {
    channel.untrack()
    supabase.removeChannel(channel)
  }
}, [libraryId, userId])
```

**Broadcast — custom events without DB writes (ephemeral signals):**

```ts
// Useful for: "user is typing", cursor position, emoji reactions, transient state
const channel = supabase.channel(`session:${sessionId}`)

// Send a signal to all other subscribers
await channel.send({
  type: 'broadcast',
  event: 'typing',
  payload: { user_id: userId },
})

// Receive
channel.on('broadcast', { event: 'typing' }, (payload) => {
  setTypingUsers(prev => [...new Set([...prev, payload.user_id])])
})
```

Presence vs Broadcast:
- **Presence**: persistent while subscribed — full state sync on every join/leave. Use for "who is here."
- **Broadcast**: fire-and-forget ephemeral events — no state, no history. Use for transient signals.

---

## Edge Functions

```ts
// supabase/functions/process-upload/index.ts
// Use npm: imports + Deno.serve (Supabase runtime v2+, Deno 1.35+)
// Never import serve from deno.land/std — that pattern is deprecated.
import { createClient } from 'npm:@supabase/supabase-js@2'

Deno.serve(async (req) => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!,
  )
  const { bookId } = await req.json()
  // ... processing
  return new Response(JSON.stringify({ ok: true }), {
    headers: { 'Content-Type': 'application/json' },
  })
})
```

Deploy: `supabase functions deploy process-upload`

Call from Next.js or Expo:
```ts
await supabase.functions.invoke('process-upload', { body: { bookId } })
```

**CORS for browser clients** — add to every Edge Function that a web client calls:
```ts
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') return new Response('ok', { headers: corsHeaders })
  // ... handler
  return new Response(JSON.stringify(result), { headers: { ...corsHeaders, 'Content-Type': 'application/json' } })
})
```

---

## Migrations

Schema changes go in `supabase/migrations/`. Never edit migrations that have already been applied — add a new one.

```bash
# Create a new migration file
supabase migration new add_bookmarks_table

# Apply migrations to your linked remote project
supabase db push

# Reset local dev DB and replay all migrations
supabase db reset

# Pull remote schema changes into a migration file (when you edited via the dashboard)
supabase db pull
```

Migration file naming: `supabase/migrations/YYYYMMDDHHMMSS_description.sql`

```sql
-- supabase/migrations/20240601120000_add_bookmarks.sql
CREATE TABLE bookmarks (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  book_id uuid NOT NULL REFERENCES books(id) ON DELETE CASCADE,
  created_at timestamptz DEFAULT now(),
  UNIQUE(user_id, book_id)
);

ALTER TABLE bookmarks ENABLE ROW LEVEL SECURITY;

CREATE POLICY "users_own_bookmarks" ON bookmarks
  FOR ALL TO authenticated
  USING ((select auth.uid()) = user_id)
  WITH CHECK ((select auth.uid()) = user_id);

CREATE INDEX bookmarks_user_id_idx ON bookmarks (user_id);
```

---

## pgvector — Semantic Search & Embeddings

Useful for Motamo question similarity, deduplication, and "find related prompts."

**Enable the extension:**
```sql
-- In a migration file
create extension if not exists vector with schema extensions;
```

**Add an embedding column:**
```sql
alter table questions
  add column embedding vector(1536); -- 1536 for text-embedding-3-small / ada-002

-- Index for fast approximate nearest-neighbor search
create index on questions using hnsw (embedding vector_cosine_ops);
-- HNSW: better recall/speed, no training step, fine on an empty table (default choice).
-- ivfflat alternative (smaller build, needs existing rows): using ivfflat (...) with (lists = 100)
```

**Generate embeddings (Edge Function):**
```ts
// supabase/functions/embed-question/index.ts
import { createClient } from 'jsr:@supabase/supabase-js@2'

Deno.serve(async (req) => {
  const { id, text } = await req.json()

  // Call OpenAI embeddings API
  const res = await fetch('https://api.openai.com/v1/embeddings', {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${Deno.env.get('OPENAI_API_KEY')}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ model: 'text-embedding-3-small', input: text }),
  })
  const { data } = await res.json()
  const embedding = data[0].embedding

  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )
  await supabase.from('questions').update({ embedding }).eq('id', id)

  return new Response(JSON.stringify({ ok: true }), { headers: { 'Content-Type': 'application/json' } })
})
```

**RPC for similarity search (SQL function):**
```sql
-- supabase/migrations/20240101_match_questions.sql
create or replace function match_questions(
  query_embedding vector(1536),
  match_threshold  float    default 0.75,
  match_count      int      default 10
)
returns table (
  id          uuid,
  content     text,
  similarity  float
)
language sql stable
as $$
  select
    id,
    content,
    1 - (embedding <=> query_embedding) as similarity
  from questions
  where 1 - (embedding <=> query_embedding) > match_threshold
  order by embedding <=> query_embedding  -- <=> is cosine distance
  limit match_count;
$$;
```

**Call from client:**
```ts
// 1. Get embedding for the search query (call Edge Function or server action)
const { data: embeddingData } = await supabase.functions.invoke('embed-question', {
  body: { text: searchQuery },
})

// 2. Run similarity search via rpc()
const { data: matches } = await supabase.rpc('match_questions', {
  query_embedding: embeddingData.embedding,
  match_threshold: 0.78,
  match_count: 5,
})
// matches: Array<{ id, content, similarity }>
```

Operators:
- `<=>` cosine distance (most common for text; normalise first)
- `<->` L2 / Euclidean distance
- `<#>` inner product (negate result for similarity)

---

## Environment Variables

| Variable | Where used | Notes |
|----------|-----------|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | Web client + server | Public — the project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Web auth client | Public — safe in browser |
| `SUPABASE_SERVICE_ROLE_KEY` | Web server only | SECRET — no NEXT_PUBLIC_ prefix |
| `EXPO_PUBLIC_SUPABASE_URL` | Expo | Bundled in app — same as URL |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | Expo | Bundled in app — anon key only |

`.env.local` (web):
```
NEXT_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...
```

`.env` (Expo — committed) + `.env.local` (secrets — gitignored):
```
EXPO_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJ...
```

---

## Database Functions — `rpc()`

Call Postgres functions from the client. Use when you need a transaction, complex logic that shouldn't run in JS, or a computed result that isn't a simple `SELECT`.

```sql
-- supabase/migrations/[timestamp]_add_toggle_bookmark.sql
CREATE OR REPLACE FUNCTION toggle_bookmark(p_book_id uuid)
RETURNS json
LANGUAGE plpgsql
SECURITY DEFINER        -- runs as the function owner, bypasses RLS for internal logic
SET search_path = ''    -- required for SECURITY DEFINER: blocks search_path hijacking
AS $$
DECLARE
  p_user_id uuid := (select auth.uid());  -- NEVER accept user_id as a parameter on a
                                          -- SECURITY DEFINER fn: any caller could pass someone else's
  existing_id uuid;
BEGIN
  IF p_user_id IS NULL THEN RAISE EXCEPTION 'not authenticated'; END IF;

  SELECT id INTO existing_id FROM public.bookmarks
    WHERE book_id = p_book_id AND user_id = p_user_id;

  IF existing_id IS NOT NULL THEN
    DELETE FROM public.bookmarks WHERE id = existing_id;
    RETURN json_build_object('bookmarked', false);
  ELSE
    INSERT INTO public.bookmarks (book_id, user_id) VALUES (p_book_id, p_user_id);
    RETURN json_build_object('bookmarked', true);
  END IF;
END;
$$;

-- Lock down execution: functions are executable by PUBLIC (incl. anon) by default
REVOKE EXECUTE ON FUNCTION toggle_bookmark(uuid) FROM public, anon;
GRANT EXECUTE ON FUNCTION toggle_bookmark(uuid) TO authenticated;
```

```ts
// Client call — matches the function name exactly; identity comes from the JWT, not an argument
const { data, error } = await supabase.rpc('toggle_bookmark', { p_book_id: bookId })
// data = { bookmarked: true } or { bookmarked: false }
```

**When to use `rpc()` over client queries:**
- Multi-step operations that must be atomic (insert + decrement count)
- Computed aggregates cheaper in SQL than fetching rows to JS
- Security: logic that shouldn't be visible in client code
- Avoid round-trips: combine what would be 2–3 queries into one

---

## Optimistic Updates

Update the UI immediately; roll back on error. Never wait for the server for state the user just explicitly changed.

```tsx
// hooks/useBookmarks.ts — Expo / React Native pattern
import { useState, useCallback } from 'react'
import { supabase } from '@/lib/supabase'

export function useBookmarks(initialBookmarks: string[]) {
  const [bookmarked, setBookmarked] = useState(new Set(initialBookmarks))

  const toggle = useCallback(async (bookId: string) => {
    const wasBookmarked = bookmarked.has(bookId)

    // 1. Update UI immediately
    setBookmarked(prev => {
      const next = new Set(prev)
      wasBookmarked ? next.delete(bookId) : next.add(bookId)
      return next
    })

    // 2. Persist — rollback on failure
    const { error } = await supabase.rpc('toggle_bookmark', { p_book_id: bookId })

    if (error) {
      setBookmarked(prev => {
        const next = new Set(prev)
        wasBookmarked ? next.add(bookId) : next.delete(bookId)
        return next
      })
      console.error('[bookmark]', error.message)
    }
  }, [bookmarked])

  return { bookmarked, toggle }
}
```

**Next.js / Server Action version with `useOptimistic` (React 19 / Next.js 15):**
```tsx
'use client'
import { useOptimistic, useTransition } from 'react'
import { toggleBookmark } from '@/actions/bookmarks'

function BookmarkButton({ bookId, initialBookmarked }: Props) {
  const [optimisticBookmarked, setOptimistic] = useOptimistic(initialBookmarked)
  const [, startTransition] = useTransition()

  const handlePress = () => {
    startTransition(async () => {
      setOptimistic(v => !v)       // immediate UI update
      await toggleBookmark(bookId)  // server action derives the user from the session; on error, React reverts
    })
  }

  return <BookmarkIcon filled={optimisticBookmarked} onPress={handlePress} />
}
```

---

## Checklist

- [ ] Service role key has no `NEXT_PUBLIC_` prefix and is never imported in a `'use client'` file
- [ ] All tables touched by anon key have RLS enabled + policies (`(select auth.uid())`, `TO authenticated`, `WITH CHECK`, indexed policy columns; views use `security_invoker`)
- [ ] Types generated from live schema (`supabase gen types typescript`)
- [ ] `@supabase/ssr` used for Next.js auth (not deprecated `auth-helpers`)
- [ ] Middleware calls `getUser()` on every request to refresh sessions
- [ ] Storage buckets: public bucket for user-facing assets, private bucket for sensitive docs
- [ ] RN: `detectSessionInUrl: false` in Supabase client config
- [ ] RN: `SecureStoreAdapter` (from `expo-secure-store`) passed as `auth.storage` — not bare AsyncStorage, which is unencrypted
- [ ] RN: `AppState` listener calls `startAutoRefresh()` / `stopAutoRefresh()` so token refresh only runs in the foreground
- [ ] Realtime channels are removed (`supabase.removeChannel`) in effect cleanup / on blur — no leaked subscriptions
- [ ] RN OAuth: `Linking` listener in root layout to handle auth redirects; redirect URL registered in Supabase dashboard
- [ ] `SECURITY DEFINER` functions: `SET search_path = ''`, identity from `auth.uid()` (never a user_id param), `REVOKE ... FROM public, anon`
- [ ] Edge Functions use `SUPABASE_SERVICE_ROLE_KEY` from `Deno.env`, not client-side key
