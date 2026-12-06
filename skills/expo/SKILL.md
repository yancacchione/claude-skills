---
name: expo
description: Expo Router + React Native patterns for Yan's mobile stack — file-based routing, Supabase integration, Reanimated 3, JetBrains Mono variable font, calm/typography-led UI (Motamo App aesthetic), PostHog analytics, EAS Build. Invoke with /expo or auto-triggers when Expo, React Native, Expo Router, or mobile app work is mentioned.
---

# Expo Skill

You build Expo apps in Yan's style: Expo Router v3+, TypeScript, Supabase (anon key + RLS), Reanimated 3, JetBrains Mono variable font, dark terminal aesthetic, PostHog analytics. Calm, typography-led UI — no decorative animations, no bright colors, every element earns its place.

---

## Project Baseline

```bash
# Start from scratch
npx create-expo-app@latest app-name --template blank-typescript
cd app-name

# Core deps
npx expo install expo-router react-native-reanimated react-native-gesture-handler
npx expo install react-native-safe-area-context react-native-screens
npx expo install expo-font @expo-google-fonts/jetbrains-mono  # or load locally
npx expo install expo-haptics expo-image expo-linear-gradient
npx expo install @supabase/supabase-js @react-native-async-storage/async-storage react-native-url-polyfill
npx expo install posthog-react-native
```

`app.json` essentials:
```json
{
  "expo": {
    "name": "Motamo",
    "slug": "motamo",
    "scheme": "motamo",
    "platforms": ["ios", "android"],
    "ios": {
      "supportsTablet": false,
      "bundleIdentifier": "so.motamo.app",
      "infoPlist": {
        "ITSAppUsesNonExemptEncryption": false
      }
    },
    "android": {
      "package": "so.motamo.app"
    },
    "plugins": [
      "expo-router",
      "expo-font",
      ["expo-build-properties", { "ios": { "newArchEnabled": true }, "android": { "newArchEnabled": true } }]
    ],
    "experiments": {
      "typedRoutes": true
    }
  }
}
```

---

## File-Based Routing (Expo Router v3)

```
app/
  _layout.tsx          ← Root layout (providers, fonts, auth gate)
  (auth)/
    _layout.tsx        ← Auth stack layout
    login.tsx
    signup.tsx
  (tabs)/
    _layout.tsx        ← Tab bar layout
    index.tsx          ← /  (home)
    library.tsx        ← /library
    profile.tsx        ← /profile
  prompts/
    [id].tsx           ← /prompts/:id  (dynamic segment)
  journal/
    _layout.tsx        ← Modal stack
    new.tsx            ← /journal/new
```

Root layout — fonts, providers, auth guard:
```tsx
// app/_layout.tsx
import { Stack } from 'expo-router'
import { useEffect } from 'react'
import * as SplashScreen from 'expo-splash-screen'
import { useFonts } from 'expo-font'
import { StatusBar } from 'expo-status-bar'
import { GestureHandlerRootView } from 'react-native-gesture-handler'
import { PostHogProvider } from 'posthog-react-native'

SplashScreen.preventAutoHideAsync()

export default function RootLayout() {
  const [fontsLoaded] = useFonts({
    'JetBrainsMono': require('../assets/fonts/JetBrainsMono[wght].ttf'),
  })

  useEffect(() => {
    if (fontsLoaded) SplashScreen.hideAsync()
  }, [fontsLoaded])

  if (!fontsLoaded) return null

  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <PostHogProvider apiKey={process.env.EXPO_PUBLIC_POSTHOG_KEY!} options={{ host: 'https://us.i.posthog.com' }}>
        <StatusBar style="light" />
        <Stack screenOptions={{ headerShown: false, animation: 'slide_from_right' }} />
      </PostHogProvider>
    </GestureHandlerRootView>
  )
}
```

Navigation:
```tsx
import { Link, router } from 'expo-router'

// Declarative
<Link href="/library">Library</Link>
<Link href={{ pathname: '/prompts/[id]', params: { id: prompt.id } }}>View</Link>

// Imperative
router.push('/library')
router.push({ pathname: '/prompts/[id]', params: { id } })
router.replace('/login')    // replace history (after auth)
router.back()
router.dismiss()            // close a modal

// Typed routes — pathname and params are checked at compile time (typedRoutes: true in app.json)
import type { Href } from 'expo-router'
function NavButton({ to }: { to: Href }) { return <Pressable onPress={() => router.push(to)} /> }
// <Link href="/typo"> becomes a type error — catches bad routes before runtime
```

Reading params from a dynamic route:
```tsx
import { useLocalSearchParams } from 'expo-router'

// app/prompts/[id].tsx — the generic asserts the shape; without it id is string | string[]
function PromptScreen() {
  const { id } = useLocalSearchParams<{ id: string }>()
  return <PromptView id={id} />
}
```

Auth guard — redirect based on session state (call in root `_layout.tsx`):
```tsx
import { useEffect } from 'react'
import { useRouter, useSegments } from 'expo-router'
import type { Session } from '@supabase/supabase-js'

export function useAuthGuard(session: Session | null, loading: boolean) {
  const segments = useSegments()
  const router = useRouter()
  useEffect(() => {
    if (loading) return
    const inAuthGroup = segments[0] === '(auth)'
    if (!session && !inAuthGroup) router.replace('/(auth)/login')
    if (session && inAuthGroup) router.replace('/')
  }, [session, loading, segments])
}
// In _layout.tsx: const { session, loading } = useSession(); useAuthGuard(session, loading)
```

Detecting active route (no custom active state needed):
```tsx
import { usePathname } from 'expo-router'

function MyTabBar() {
  const pathname = usePathname() // '/library', '/profile', etc.
  const isActive = (href: string) => pathname === href
}
```

Modal presentation:
```tsx
// app/(tabs)/_layout.tsx — open modals over tabs
<Stack>
  <Stack.Screen name="index" />
  <Stack.Screen
    name="journal/new"
    options={{
      presentation: 'modal',           // iOS sheet
      animation: 'slide_from_bottom',
    }}
  />
</Stack>
```

---

## Haptics (expo-haptics)

Three feedback tiers — match strength to the action weight:

```tsx
import * as Haptics from 'expo-haptics'

// Selection change — lightest, for pickers and scroll-to-select
await Haptics.selectionAsync()

// Impact — taps, toggles, confirmations
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light)   // tap / toggle
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium)  // confirm / save
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Heavy)   // destructive / milestone

// Notification — async operation result
await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success)
await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Warning)
await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error)
```

Rules:
- Fire on press (`onPress` / `onPressIn`), not on release — `onPressOut` feels disconnected
- Never fire on passive events (scroll, focus, data load)
- No-ops in Simulator and Expo Go — no guard needed; safe to call unconditionally
- Android haptics are weaker than iOS; `Light` + `Success`/`Error` are the most reliable cross-platform choices

---

## Typography — JetBrains Mono Variable

Yan uses JetBrains Mono as the single typeface: monospace, terminal aesthetic, variable weight axis (100–800). Every text element in the app goes through a typed `Text` wrapper.

**Load the variable font:**
```tsx
// assets/fonts/ should contain JetBrainsMono[wght].ttf
// In _layout.tsx:
const [fontsLoaded] = useFonts({
  'JetBrainsMono': require('../assets/fonts/JetBrainsMono[wght].ttf'),
})
```

**Typed `<Text>` wrapper:**
```tsx
// components/Text.tsx
import { Text as RNText, TextProps, StyleSheet } from 'react-native'

type Weight = 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800
type TextVariant = 'display' | 'heading' | 'body' | 'caption' | 'label' | 'mono'

const VARIANT_STYLES: Record<TextVariant, { fontSize: number; lineHeight: number; weight: Weight }> = {
  display:  { fontSize: 32, lineHeight: 40,  weight: 300 },
  heading:  { fontSize: 18, lineHeight: 26,  weight: 400 },
  body:     { fontSize: 15, lineHeight: 24,  weight: 300 },
  caption:  { fontSize: 12, lineHeight: 18,  weight: 300 },
  label:    { fontSize: 11, lineHeight: 16,  weight: 500 },
  mono:     { fontSize: 13, lineHeight: 20,  weight: 400 },
}

interface Props extends TextProps {
  variant?: TextVariant
  weight?: Weight
  color?: string
  dimmed?: boolean
}

export function Text({ variant = 'body', weight, color, dimmed, style, ...props }: Props) {
  const v = VARIANT_STYLES[variant]
  const w = weight ?? v.weight
  return (
    <RNText
      style={[
        {
          fontFamily: 'JetBrainsMono',
          fontVariationSettings: `'wght' ${w}`,
          fontSize: v.fontSize,
          lineHeight: v.lineHeight,
          color: dimmed ? C.textDim : (color ?? C.text),
        },
        style,
      ]}
      {...props}
    />
  )
}
```

**Variable weight animation** (kinetic typography):
```tsx
import Animated, { useSharedValue, useAnimatedStyle, withTiming } from 'react-native-reanimated'

// Weight pulses on press — micro-interaction for interactive labels
function InteractiveLabel({ text }: { text: string }) {
  const weight = useSharedValue(300)

  const style = useAnimatedStyle(() => ({
    fontFamily: 'JetBrainsMono',
    fontVariationSettings: `'wght' ${weight.value}`,  // ⚠️ see note below
    fontSize: 15,
    color: '#e4e4e7',
  }))

  return (
    <Pressable
      onPressIn={() => { weight.value = withTiming(600, { duration: 100 }) }}
      onPressOut={() => { weight.value = withTiming(300, { duration: 200 }) }}
    >
      <Animated.Text style={style}>{text}</Animated.Text>
    </Pressable>
  )
}

// Note: fontVariationSettings animation requires React Native 0.76+ (New Architecture).
// On older versions, animate opacity/scale instead — fontVariationSettings snaps.
```

---

## Calm UI — Motamo Aesthetic

Dark, minimal, typography-first. No drop shadows. No gradients except fades. No bouncy animations for transitions — only springs for direct-touch interactions.

**Theme constants:**
```ts
// constants/theme.ts
export const C = {
  // Surfaces
  bg:         '#0a0a0a',  // page background
  surface:    '#111111',  // card surface
  surfaceAlt: '#171717',  // elevated surface
  border:     '#262626',  // subtle separator

  // Text
  text:       '#e4e4e7',  // primary text
  textSub:    '#a1a1aa',  // secondary text
  textDim:    '#52525b',  // placeholder / disabled

  // Accent (use sparingly)
  accent:     '#a1a1aa',  // neutral accent — not blue, not green
  accentWarm: '#d4a97a',  // warm accent for bookmarks / saved state

  // Spacing
  pagePad:    20,
  gap:        12,
  gapLg:      20,
  radius:     12,
  radiusSm:   8,
} as const
```

**Question / quote card:**
```tsx
// components/QuestionCard.tsx
import { View, Pressable, StyleSheet } from 'react-native'
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated'
import { Text } from './Text'
import { C } from '@/constants/theme'

export function QuestionCard({ question, onPress }: { question: string; onPress?: () => void }) {
  const scale = useSharedValue(1)
  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))

  return (
    <Pressable
      onPressIn={() => { scale.value = withSpring(0.98, { damping: 20, stiffness: 400 }) }}
      onPressOut={() => { scale.value = withSpring(1,    { damping: 20, stiffness: 400 }) }}
      onPress={onPress}
    >
      <Animated.View style={[styles.card, style]}>
        <Text variant="body" style={styles.text}>{question}</Text>
      </Animated.View>
    </Pressable>
  )
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: C.surface,
    borderRadius: C.radius,
    padding: 20,
    borderWidth: 1,
    borderColor: C.border,
  },
  text: {
    lineHeight: 26,
    letterSpacing: 0.1,
  },
})
```

**Empty state (breathing, not bouncy):**
```tsx
import Animated, {
  useSharedValue, useAnimatedStyle, withRepeat, withTiming, cancelAnimation, Easing,
} from 'react-native-reanimated'
import { useFocusEffect } from 'expo-router'
import { useCallback } from 'react'

function EmptyState({ message = 'nothing here yet.' }: { message?: string }) {
  const opacity = useSharedValue(0.3)

  useFocusEffect(useCallback(() => {
    opacity.value = withRepeat(withTiming(0.6, { duration: 2800, easing: Easing.inOut(Easing.sin) }), -1, true)
    return () => { cancelAnimation(opacity); opacity.value = 0.3 }
  }, []))

  const style = useAnimatedStyle(() => ({ opacity: opacity.value }))

  return (
    <Animated.Text style={[{ fontFamily: 'JetBrainsMono', fontSize: 14, color: C.textDim, textAlign: 'center' }, style]}>
      {message}
    </Animated.Text>
  )
}
// 2800ms per half-cycle. Easing.inOut(Easing.sin) = biological sine-wave rhythm.
// Never withSpring for ambient animation — springs are for direct touch only.
```

---

## Supabase Integration

See `/supabase` skill for the full reference. The Expo-specific setup:

```ts
// lib/supabase.ts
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
      detectSessionInUrl: false,
    },
  }
)
```

Data hook pattern:
```ts
// hooks/useQuestions.ts
import { useEffect, useState } from 'react'
import { supabase } from '@/lib/supabase'
import type { Tables } from '@/types/supabase'

export function useQuestions(userId: string | undefined) {
  const [questions, setQuestions] = useState<Tables<'questions'>[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    if (!userId) return
    supabase
      .from('questions')
      .select('*')
      .eq('user_id', userId)
      .order('created_at', { ascending: false })
      .then(({ data, error }) => {
        if (error) setError(error.message)
        else setQuestions(data)
        setLoading(false)
      })
  }, [userId])

  return { questions, loading, error }
}
```

---

## Reanimated 3 Quick-Reference (Expo Context)

See `/animate` skill for the full reference. The patterns you use most:

```tsx
import Animated, {
  useSharedValue, useAnimatedStyle,
  withSpring, withTiming, withSequence, withDelay, withRepeat,
  FadeIn, FadeOut, SlideInDown, SlideInRight,
  LinearTransition, LayoutAnimationConfig,
  Easing, interpolate, Extrapolation, cancelAnimation,
} from 'react-native-reanimated'
import { Gesture, GestureDetector } from 'react-native-gesture-handler'

// Enter/exit on mount — most common need
<Animated.View entering={FadeIn.duration(250)} exiting={FadeOut.duration(200)}>

// Modal slides up from bottom
<Animated.View entering={SlideInDown.springify().damping(22).stiffness(200)}>

// Press feedback — NEVER setState for this
const scale = useSharedValue(1)
const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }))
<Pressable
  onPressIn={() => { scale.value = withSpring(0.97, { damping: 20, stiffness: 400 }) }}
  onPressOut={() => { scale.value = withSpring(1, { damping: 20, stiffness: 400 }) }}
>

// List reorder / add / remove
<Animated.View layout={LinearTransition.springify().damping(18)}>

// Suppress enter on first render (live lists)
<LayoutAnimationConfig skipEntering>
  <FlatList renderItem={({ item }) => <Animated.View entering={FadeIn.duration(250)}>}/>
</LayoutAnimationConfig>

// Scroll-driven header
const scrollY = useSharedValue(0)
const handler = useAnimatedScrollHandler({ onScroll: (e) => { scrollY.value = e.contentOffset.y } })
const headerStyle = useAnimatedStyle(() => ({
  opacity: interpolate(scrollY.value, [0, 60], [1, 0], Extrapolation.CLAMP),
}))
```

Spring presets for Motamo:
```ts
const SPRING_SNAP    = { damping: 20, stiffness: 400 }  // press feedback, snappy
const SPRING_ENTER   = { damping: 22, stiffness: 200 }  // sheet open, screen enter
const SPRING_CARD    = { damping: 22, stiffness: 180 }  // contemplative — slow, deliberate
```

---

## PostHog Analytics

```tsx
// In a component:
import { usePostHog } from 'posthog-react-native'

const posthog = usePostHog()

// Identify user after login
posthog.identify(user.id, {
  email: user.email,
  created_at: user.created_at,
})

// Capture events
posthog.capture('question_saved', { question_id: id, source: 'swipe' })
posthog.capture('journal_session_started', { duration_ms: 0 })

// Screen view — Expo Router does this automatically with the PostHogProvider
// No manual screen capture needed if using expo-router

// Reset on logout
posthog.reset()
```

---

## EAS Build / TestFlight

```bash
# Configure EAS (first time)
eas build:configure

# Build for TestFlight (iOS Ad Hoc / AppStore)
eas build --platform ios --profile preview   # ad hoc — internal team
eas build --platform ios --profile production  # App Store

# Submit to TestFlight
eas submit --platform ios --latest
```

`eas.json`:
```json
{
  "build": {
    "preview": {
      "distribution": "internal",
      "ios": { "simulator": false }
    },
    "production": {
      "ios": {
        "bundleIdentifier": "so.motamo.app"
      }
    }
  }
}
```

Bundle ID: `so.motamo.app` — set in `app.json` ios.bundleIdentifier and confirmed in EAS.

---

## Safe Area & Keyboard

```tsx
import { useSafeAreaInsets } from 'react-native-safe-area-context'

function Screen() {
  const insets = useSafeAreaInsets()
  return (
    <View style={{ flex: 1, paddingTop: insets.top, paddingBottom: insets.bottom }}>
      {/* content */}
    </View>
  )
}
```

Keyboard-aware input (Reanimated 3 — better than KeyboardAvoidingView):
```tsx
import { useAnimatedKeyboard, useAnimatedStyle } from 'react-native-reanimated'

function InputBar() {
  const keyboard = useAnimatedKeyboard()
  const style = useAnimatedStyle(() => ({
    transform: [{ translateY: -keyboard.height.value }],
  }))
  return (
    <Animated.View style={[styles.bar, style]}>
      <TextInput placeholder="reflect…" />
    </Animated.View>
  )
}
```

---

## Environment Variables

```
# .env (committed — public values only)
EXPO_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJ...
EXPO_PUBLIC_POSTHOG_KEY=phc_...

# .env.local (gitignored — if any server-side secrets needed for scripts)
SUPABASE_SERVICE_ROLE_KEY=eyJ...
```

Access in app: `process.env.EXPO_PUBLIC_*` — bundled at build time. Only `EXPO_PUBLIC_` prefix is accessible in the app bundle.

---

## Secure Storage — `expo-secure-store`

AsyncStorage is unencrypted — use `expo-secure-store` for anything sensitive: auth refresh tokens, API keys, user secrets. Backed by iOS Keychain and Android EncryptedSharedPreferences.

```bash
npx expo install expo-secure-store
```

```ts
// lib/secure.ts — typed wrappers for the common operations
import * as SecureStore from 'expo-secure-store'

export const Secure = {
  set: (key: string, value: string) => SecureStore.setItemAsync(key, value),
  get: (key: string) => SecureStore.getItemAsync(key),
  delete: (key: string) => SecureStore.deleteItemAsync(key),
}
```

**Replace AsyncStorage for Supabase session tokens** — the Supabase client's `auth.storage` option accepts any storage adapter; swap it for SecureStore:

```ts
// lib/supabase.ts
import * as SecureStore from 'expo-secure-store'
import { createClient } from '@supabase/supabase-js'

const SecureStoreAdapter = {
  getItem:    (key: string) => SecureStore.getItemAsync(key),
  setItem:    (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
}

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!,
  {
    auth: {
      storage: SecureStoreAdapter,  // ← secure instead of AsyncStorage
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: false,
    },
  }
)
```

**SecureStore limits:**
- Max value size: 2048 bytes — for larger values (JWTs with many claims), store a compact reference key and fetch from a secure backend
- Not available in Expo Go on Android < 6.0 (use `AsyncStorage` fallback)
- Key names: lowercase letters, digits, `-`, `_` only — avoid dots or slashes

**On logout — always clear all secure keys:**

```ts
// auth/logout.ts
import * as SecureStore from 'expo-secure-store'
import { supabase } from '@/lib/supabase'

export async function logout() {
  await supabase.auth.signOut()
  // If you stored any extra secure values alongside the session:
  await Promise.all([
    SecureStore.deleteItemAsync('push_token'),
    SecureStore.deleteItemAsync('user_prefs'),
  ]).catch(() => {})  // ignore errors on keys that don't exist
}
```

---

## Screen Lifecycle — `useFocusEffect`

React effects run once on mount. Screens in Expo Router stay mounted in the background, so `useEffect` does **not** re-run when a user navigates back. Use `useFocusEffect` to refresh data, restart animations, or cancel them when the screen loses focus.

```tsx
import { useFocusEffect } from 'expo-router'
import { useCallback } from 'react'
import { supabase } from '@/lib/supabase'

function LibraryScreen() {
  const [books, setBooks] = useState<Book[]>([])

  // Runs every time this screen comes into focus (mount + back navigation)
  useFocusEffect(useCallback(() => {
    let active = true
    supabase.from('books').select('*').order('created_at', { ascending: false })
      .then(({ data }) => { if (active && data) setBooks(data) })
    return () => { active = false }  // cleanup prevents stale setState on fast nav
  }, []))

  return <BookList books={books} />
}
```

Rule of thumb:
- `useEffect` → one-time setup (subscriptions, timers that persist across nav)
- `useFocusEffect` → data that may have changed while this screen was hidden

```tsx
// Cancel an animation loop when the screen loses focus
// ⚠️ useSharedValue must be called at component level — NOT inside the callback.
// Inside a callback it creates a new shared value on every focus → leaks memory and
// cancels the wrong ref.
function AnimatedScreen() {
  const sv = useSharedValue(0)  // stable ref, created once

  useFocusEffect(useCallback(() => {
    sv.value = withRepeat(withTiming(1, { duration: 2000 }), -1, true)
    return () => { cancelAnimation(sv) }
  }, [sv]))

  // ...
}
```

`useIsFocused` — read focus state reactively (useful for conditional rendering, not lifecycle side effects):
```tsx
import { useIsFocused } from '@react-navigation/native'

function RecordButton() {
  const focused = useIsFocused()
  if (!focused) return null  // stop camera preview when screen loses focus
  return <Camera />
}
```

---

## Push Notifications (`expo-notifications`)

```bash
npx expo install expo-notifications expo-device expo-constants
```

**Permission + token request (call once at app startup):**

```tsx
// lib/notifications.ts
import * as Notifications from 'expo-notifications'
import * as Device from 'expo-device'
import Constants from 'expo-constants'

Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: false,
    shouldSetBadge: true,
  }),
})

export async function registerForPushNotificationsAsync(): Promise<string | null> {
  if (!Device.isDevice) return null  // simulators don't get push tokens

  const { status: existing } = await Notifications.getPermissionsAsync()
  const { status } = existing === 'granted'
    ? { status: existing }
    : await Notifications.requestPermissionsAsync()

  if (status !== 'granted') return null

  const token = await Notifications.getExpoPushTokenAsync({
    projectId: Constants.expoConfig?.extra?.eas?.projectId,
  })
  return token.data  // 'ExponentPushToken[...]'
}
```

**Register and store in Supabase on login:**

```tsx
// In your auth success handler:
const token = await registerForPushNotificationsAsync()
if (token && user) {
  await supabase.from('profiles').update({ push_token: token }).eq('id', user.id)
}
```

**Receive notifications in-app:**

```tsx
// app/_layout.tsx — set up listeners at root
import * as Notifications from 'expo-notifications'
import { useEffect, useRef } from 'react'
import { router } from 'expo-router'

export default function RootLayout() {
  const notifListener = useRef<Notifications.EventSubscription>()
  const responseListener = useRef<Notifications.EventSubscription>()

  useEffect(() => {
    // Fires while app is foregrounded
    notifListener.current = Notifications.addNotificationReceivedListener(notif => {
      console.log('received:', notif)
    })

    // Fires when user taps the notification
    responseListener.current = Notifications.addNotificationResponseReceivedListener(response => {
      const data = response.notification.request.content.data
      if (data?.route) router.push(data.route as string)  // deep link on tap
    })

    return () => {
      notifListener.current?.remove()
      responseListener.current?.remove()
    }
  }, [])

  // ... rest of layout
}
```

**Send a push via Expo's API (from a Supabase Edge Function):**

```ts
// supabase/functions/notify/index.ts
// Deno.serve replaces the deprecated `serve` import from deno.land/std
Deno.serve(async (req) => {
  const { to, title, body, data } = await req.json()
  const res = await fetch('https://exp.host/--/api/v2/push/send', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ to, title, body, data, sound: 'default' }),
  })
  return new Response(await res.text(), { headers: { 'Content-Type': 'application/json' } })
})
```

| Gotcha | Fix |
|--------|-----|
| Token returns null on simulator | Use a real device or Expo Go on device |
| Notification doesn't appear in foreground | Set `shouldShowAlert: true` in `setNotificationHandler` |
| `projectId` undefined | Add `extra: { eas: { projectId: 'your-id' } }` to `app.json` |
| Token changes after reinstall | Store `push_token` in a column, re-upsert on each login |

---

## App State & Background Handling

Expo Router screens stay mounted in the background, but the app process can be backgrounded (home button, incoming call, lock screen) without navigating away. Use `AppState` to pause/resume subscriptions, timers, and data refreshes — not just `useFocusEffect`.

```ts
// hooks/useAppState.ts — reusable hook for foreground/background transitions
import { useEffect, useRef, useState } from 'react'
import { AppState, type AppStateStatus } from 'react-native'

export function useAppState() {
  const appState = useRef(AppState.currentState)
  const [isActive, setIsActive] = useState(AppState.currentState === 'active')

  useEffect(() => {
    const sub = AppState.addEventListener('change', (nextState: AppStateStatus) => {
      const wasActive = appState.current === 'active'
      const nowActive = nextState === 'active'
      appState.current = nextState
      setIsActive(nowActive)

      if (!wasActive && nowActive) {
        // App returned to foreground — good place to refresh stale data
        // This fires after: home → app, lock screen → unlock, notification tap
      }
    })
    return () => sub.remove()
  }, [])

  return isActive
}
```

**Pause Supabase realtime subscription while backgrounded** (saves battery, prevents stale state):

```ts
// hooks/useRealtimeQuestions.ts
import { useEffect, useRef } from 'react'
import { AppState } from 'react-native'
import { supabase } from '@/lib/supabase'

export function useRealtimeQuestions(userId: string, onChange: () => void) {
  const channelRef = useRef<ReturnType<typeof supabase.channel> | null>(null)

  const subscribe = () => {
    channelRef.current = supabase
      .channel('questions-live')
      .on('postgres_changes',
        { event: '*', schema: 'public', table: 'questions', filter: `user_id=eq.${userId}` },
        onChange,
      )
      .subscribe()
  }

  const unsubscribe = () => {
    if (channelRef.current) {
      supabase.removeChannel(channelRef.current)
      channelRef.current = null
    }
  }

  useEffect(() => {
    subscribe()

    const sub = AppState.addEventListener('change', (state) => {
      if (state === 'active') subscribe()
      else unsubscribe()   // 'background' or 'inactive'
    })

    return () => {
      unsubscribe()
      sub.remove()
    }
  }, [userId])
}
```

**Refresh stale data on foreground return** (data may have changed while app was backgrounded):

```ts
// In a screen or data hook
import { useEffect, useRef } from 'react'
import { AppState } from 'react-native'

function useRefreshOnForeground(refresh: () => void) {
  const appState = useRef(AppState.currentState)

  useEffect(() => {
    const sub = AppState.addEventListener('change', (nextState) => {
      if (appState.current !== 'active' && nextState === 'active') {
        refresh()
      }
      appState.current = nextState
    })
    return () => sub.remove()
  }, [refresh])
}

// Usage in a screen component:
function LibraryScreen() {
  const fetchBooks = useCallback(() => {
    supabase.from('books').select('*').then(({ data }) => { if (data) setBooks(data) })
  }, [])

  useRefreshOnForeground(fetchBooks)
  // ...
}
```

**Stop animations when backgrounded** (saves CPU/GPU):

```ts
import { cancelAnimation } from 'react-native-reanimated'

useEffect(() => {
  const sub = AppState.addEventListener('change', (state) => {
    if (state !== 'active') {
      cancelAnimation(loopingValue)   // stop looping sharedValues
    } else {
      // restart animation
      loopingValue.value = withRepeat(withTiming(1, { duration: 2000 }), -1, true)
    }
  })
  return () => sub.remove()
}, [])
```

**AppState values:**

| Value | When |
|-------|------|
| `'active'` | App is in foreground and focused |
| `'inactive'` | iOS only: transitioning (call, control center, home gesture mid-swipe) |
| `'background'` | App is backgrounded (home button, lock screen) |

**Rules:**
- Always check `appState.current !== 'active' && nextState === 'active'` for foreground return — not just `nextState === 'active'` (fires on cold launch too).
- Remove the listener in the `useEffect` cleanup — leaked `AppState` listeners survive navigation and multiply.
- Pair `AppState` with `useFocusEffect`: screen focus catches in-app navigation; `AppState` catches OS-level backgrounding. They're complementary.

---

## Common Gotchas

| Issue | Fix |
|-------|-----|
| `useAnimatedGestureHandler` import | Removed in GH v2 — use `Gesture.Pan()` + `GestureDetector` |
| Fonts not loading on first render | `SplashScreen.preventAutoHideAsync()` + hide after `fontsLoaded` |
| `reanimated 2 failed to create a worklet` | Missing Babel plugin — add `react-native-reanimated/plugin` LAST in babel.config.js |
| Supabase session lost on cold launch | Missing `AsyncStorage` in auth config (`detectSessionInUrl: false`) |
| `window is not defined` | Add `import 'react-native-url-polyfill/auto'` before Supabase import |
| `KeyboardAvoidingView` glitches on iOS | Replace with `useAnimatedKeyboard()` from Reanimated 3 |
| FlatList items all animate on first render | Wrap with `<LayoutAnimationConfig skipEntering>` |
| `perspective` has no effect in 3D transforms | Move `{ perspective: 1000 }` to FIRST item in transform array |
| Expo Router typed routes not working | Add `"experiments": { "typedRoutes": true }` to app.json |
| iOS build fails on encryption | `ITSAppUsesNonExemptEncryption: false` in app.json `infoPlist` |

`babel.config.js`:
```js
module.exports = {
  presets: ['babel-preset-expo'],
  plugins: [
    // ... other plugins first
    'react-native-reanimated/plugin',  // MUST be last
  ],
}
```
