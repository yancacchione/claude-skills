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

On mobile, use the anon key with RLS policies. No service role key in native apps.

```ts
// lib/supabase.ts — single client for the whole app
import 'react-native-url-polyfill/auto'
import AsyncStorage from '@react-native-async-storage/async-storage'
import { createClient } from '@supabase/supabase-js'
import type { Database } from '@/types/supabase'

export const supabase = createClient<Database>(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!,
  {
    auth: {
      storage: AsyncStorage,
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: false,  // no URL-based auth in RN
    },
  }
)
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

// Soft delete (updated_at + is_deleted pattern)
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

-- Users can read their own rows (most common pattern)
CREATE POLICY "users_read_own" ON books
  FOR SELECT USING (auth.uid() = user_id);

-- Users can insert rows linked to themselves
CREATE POLICY "users_insert_own" ON books
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Users can update/delete their own rows
CREATE POLICY "users_modify_own" ON books
  FOR ALL USING (auth.uid() = user_id);

-- Public read (e.g. for a public gallery or motamo prompt feed)
CREATE POLICY "public_read" ON books
  FOR SELECT USING (is_public = true);

-- Service role bypasses all RLS — no policy needed for server-side service-role queries
```

RLS debugging tip: use `auth.uid()` in a Supabase SQL editor query to simulate a user's session:
```sql
-- In Supabase SQL editor: set role and uid to test a policy
SET request.jwt.claims = '{"sub":"<user-id>","role":"authenticated"}';
SELECT * FROM books;
```

---

## Realtime Subscriptions (Expo / React)

```ts
// Subscribe to INSERT events on a table (e.g. new prompts in a feed)
useEffect(() => {
  const channel = supabase
    .channel('new-prompts')
    .on(
      'postgres_changes',
      { event: 'INSERT', schema: 'public', table: 'prompts', filter: `user_id=eq.${userId}` },
      (payload) => {
        setPrompts(prev => [payload.new as Prompt, ...prev])
      }
    )
    .subscribe()

  return () => { supabase.removeChannel(channel) }
}, [userId])
```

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
  FOR ALL USING (auth.uid() = user_id);
```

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
CREATE OR REPLACE FUNCTION toggle_bookmark(p_book_id uuid, p_user_id uuid)
RETURNS json
LANGUAGE plpgsql
SECURITY DEFINER  -- runs as the function owner, bypasses RLS for internal logic
AS $$
DECLARE
  existing_id uuid;
BEGIN
  SELECT id INTO existing_id FROM bookmarks
    WHERE book_id = p_book_id AND user_id = p_user_id;

  IF existing_id IS NOT NULL THEN
    DELETE FROM bookmarks WHERE id = existing_id;
    RETURN json_build_object('bookmarked', false);
  ELSE
    INSERT INTO bookmarks (book_id, user_id) VALUES (p_book_id, p_user_id);
    RETURN json_build_object('bookmarked', true);
  END IF;
END;
$$;
```

```ts
// Client call — matches the function name exactly
const { data, error } = await supabase.rpc('toggle_bookmark', {
  p_book_id: bookId,
  p_user_id: userId,
})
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

  const toggle = useCallback(async (bookId: string, userId: string) => {
    const wasBookmarked = bookmarked.has(bookId)

    // 1. Update UI immediately
    setBookmarked(prev => {
      const next = new Set(prev)
      wasBookmarked ? next.delete(bookId) : next.add(bookId)
      return next
    })

    // 2. Persist — rollback on failure
    const { error } = await supabase.rpc('toggle_bookmark', {
      p_book_id: bookId,
      p_user_id: userId,
    })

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

function BookmarkButton({ bookId, userId, initialBookmarked }: Props) {
  const [optimisticBookmarked, setOptimistic] = useOptimistic(initialBookmarked)
  const [, startTransition] = useTransition()

  const handlePress = () => {
    startTransition(async () => {
      setOptimistic(v => !v)       // immediate UI update
      await toggleBookmark(bookId, userId)  // on error, React reverts
    })
  }

  return <BookmarkIcon filled={optimisticBookmarked} onPress={handlePress} />
}
```

---

## Checklist

- [ ] Service role key has no `NEXT_PUBLIC_` prefix and is never imported in a `'use client'` file
- [ ] All tables touched by anon key have RLS enabled + policies
- [ ] Types generated from live schema (`supabase gen types typescript`)
- [ ] `@supabase/ssr` used for Next.js auth (not deprecated `auth-helpers`)
- [ ] Middleware calls `getUser()` on every request to refresh sessions
- [ ] Storage buckets: public bucket for user-facing assets, private bucket for sensitive docs
- [ ] RN: `detectSessionInUrl: false` in Supabase client config
- [ ] RN: `AsyncStorage` passed as `auth.storage` so sessions persist across app restarts
- [ ] Edge Functions use `SUPABASE_SERVICE_ROLE_KEY` from `Deno.env`, not client-side key
