---
name: expo
description: Expo Router + React Native patterns for Yan's mobile stack — file-based routing, Supabase (SecureStore auth), expo-secure-store, calm/typography-led UI (Motamo App aesthetic — warm editorial light theme), EAS Build. Invoke with /expo or auto-triggers when Expo, React Native, Expo Router, or mobile app work is mentioned.
---

# Expo Skill

You build Expo apps in Yan's style: Expo Router v3+ (currently Expo 56 / RN 0.85), TypeScript, Supabase (anon key + RLS, SecureStore for auth), warm editorial light theme. Calm, typography-led UI — no decorative animations, every element earns its place.

**Check Expo 56 docs before writing any code**: https://docs.expo.dev/versions/v56.0.0/

---

## Project Baseline

```bash
# Start from scratch
npx create-expo-app@latest app-name --template blank-typescript
cd app-name

# Core deps (Expo 56 / RN 0.85 baseline)
npx expo install expo-router
npx expo install react-native-safe-area-context react-native-screens
npx expo install expo-font expo-haptics expo-image expo-secure-store
npx expo install @supabase/supabase-js react-native-url-polyfill
# Add Reanimated 3 when animation work is needed:
# npx expo install react-native-reanimated react-native-gesture-handler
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
// app/_layout.tsx — motamo-app pattern (Expo 56)
import { useFonts } from 'expo-font'
import { Stack } from 'expo-router'
import { StatusBar } from 'expo-status-bar'
import * as SplashScreen from 'expo-splash-screen'
import { useEffect } from 'react'
import { View } from 'react-native'
import { fontAssets } from '../constants/theme'

const BACKGROUND = '#F6F2EC'

SplashScreen.preventAutoHideAsync()

export default function RootLayout() {
  const [fontsLoaded] = useFonts(fontAssets)

  useEffect(() => {
    if (fontsLoaded) SplashScreen.hideAsync()
  }, [fontsLoaded])

  if (!fontsLoaded) return <View style={{ flex: 1, backgroundColor: BACKGROUND }} />

  return (
    <>
      <Stack
        screenOptions={{
          headerShown: false,
          contentStyle: { backgroundColor: BACKGROUND },
          animation: 'fade',  // default: fade (calm, not snappy)
        }}
      >
        <Stack.Screen name="(tabs)" />
        {/* Per-screen overrides: */}
        <Stack.Screen name="question/[id]" options={{ animation: 'slide_from_right' }} />
        <Stack.Screen name="journal" options={{ presentation: 'fullScreenModal', animation: 'fade' }} />
      </Stack>
      <StatusBar style="dark" backgroundColor={BACKGROUND} />
    </>
  )
}
// Add GestureHandlerRootView wrapper if adding Reanimated gestures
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

## Typography — Motamo Font Stack

Motamo uses a layered editorial type system (not monospace). Three families with distinct roles:

| Family | Use | Font names in code |
|--------|-----|-------------------|
| PP Editorial New | Questions, display text, hero moments | `editorial`, `editorialLight`, `editorialItalic`, `editorialLightItalic` |
| TWK Lausanne | UI body, labels, navigation, prose | `sans`, `sansLight`, `sansMedium`, `sansSemibold` |
| Denton Condensed | Category labels, caps labels, metadata | `condensed`, `condensedMedium`, `condensedLight` |

**Font asset map (constants/theme.ts):**
```ts
export const fonts = {
  editorial: 'PPEditorialNew-Regular',
  editorialItalic: 'PPEditorialNew-Italic',
  editorialLight: 'PPEditorialNew-Ultralight',
  editorialLightItalic: 'PPEditorialNew-UltralightItalic',
  sans: 'TWKLausanne-400',
  sansLight: 'TWKLausanne-300',
  sansMedium: 'TWKLausanne-500',
  sansSemibold: 'TWKLausanne-600',
  condensed: 'DentonCondensedTest-Regular',
  condensedMedium: 'DentonCondensedTest-Medium',
  condensedLight: 'DentonCondensedTest-Light',
} as const

export const fontAssets = {
  'PPEditorialNew-Regular': require('../assets/fonts/PPEditorialNew-Regular.otf'),
  'PPEditorialNew-Italic': require('../assets/fonts/PPEditorialNew-Italic.otf'),
  'PPEditorialNew-Ultralight': require('../assets/fonts/PPEditorialNew-Ultralight.otf'),
  'PPEditorialNew-UltralightItalic': require('../assets/fonts/PPEditorialNew-UltralightItalic.otf'),
  'TWKLausanne-300': require('../assets/fonts/TWKLausanne-300.ttf'),
  'TWKLausanne-400': require('../assets/fonts/TWKLausanne-400.ttf'),
  'TWKLausanne-500': require('../assets/fonts/TWKLausanne-500.ttf'),
  'TWKLausanne-600': require('../assets/fonts/TWKLausanne-600.ttf'),
  'DentonCondensedTest-Regular': require('../assets/fonts/DentonCondensedTest-Regular.otf'),
  'DentonCondensedTest-Medium': require('../assets/fonts/DentonCondensedTest-Medium.otf'),
  'DentonCondensedTest-Light': require('../assets/fonts/DentonCondensedTest-Light.otf'),
}
```

**Type system (constants/theme.ts):**
```ts
export const type = {
  questionDisplay: {
    fontFamily: fonts.editorial,
    fontSize: 22, lineHeight: 32,
    color: colors.text, letterSpacing: -0.2,
  },
  questionDisplayLight: {
    fontFamily: fonts.editorialLight,
    fontSize: 22, lineHeight: 32,
    color: colors.text, letterSpacing: -0.2,
  },
  heading: {
    fontFamily: fonts.sansSemibold,
    fontSize: 17, lineHeight: 24,
    color: colors.text, letterSpacing: -0.1,
  },
  body: {
    fontFamily: fonts.sans,
    fontSize: 15, lineHeight: 22, color: colors.text,
  },
  bodySecondary: {
    fontFamily: fonts.sans,
    fontSize: 15, lineHeight: 22, color: colors.textSecondary,
  },
  label: {
    fontFamily: fonts.condensed,
    fontSize: 11, lineHeight: 14,
    color: colors.textMuted, letterSpacing: 0.8,
    textTransform: 'uppercase' as const,
  },
  caption: {
    fontFamily: fonts.sansLight,
    fontSize: 13, lineHeight: 18, color: colors.textMuted,
  },
} as const
```

Use `type.*` spread directly on `Text` / `View` style props:
```tsx
<Text style={type.questionDisplay}>{question.text}</Text>
<Text style={type.label}>From your library</Text>
```

---

## Calm UI — Motamo Aesthetic

Light, warm, editorial. Off-white parchment background, warm near-black text. No drop shadows. No gradients except fades. No bouncy animations for transitions — only springs for direct-touch interactions (if Reanimated is added). The question is the hero; UI chrome stays invisible.

**Color palette (constants/theme.ts):**
```ts
export const colors = {
  // Surfaces — warm parchment scale
  background:   '#F6F2EC',  // page background
  surface:      '#EDE8DF',  // card / panel surface
  surfaceRaised:'#FAFAF7',  // elevated (modal, popover)
  border:       '#E2DBD0',  // default separator
  borderStrong: '#C8BFB3',  // stronger separator, pressed states

  // Text — warm near-black
  text:         '#1C1814',  // primary
  textSecondary:'#7A6E63',  // secondary
  textMuted:    '#A89D91',  // placeholder / disabled

  // Accent
  accent:       '#C4A882',  // warm tan — used sparingly

  // Semantic
  destructive:  '#8B2E2E',
} as const
```

**Spacing & radii:**
```ts
export const spacing = {
  xs: 4, sm: 8, md: 16, lg: 24, xl: 32, xxl: 48, xxxl: 64,
} as const

export const radius = {
  sm: 4, md: 8, lg: 16, full: 999,
} as const
```

**Question card (no Reanimated — plain Pressable opacity):**
```tsx
import { View, Pressable, Text, StyleSheet } from 'react-native'
import { colors, radius, spacing, type } from '@/constants/theme'

export function QuestionCard({ question, onPress }: { question: string; onPress?: () => void }) {
  return (
    <Pressable
      onPress={onPress}
      style={({ pressed }) => [styles.card, pressed && { opacity: 0.75 }]}
    >
      <Text style={[type.questionDisplay]}>{question}</Text>
    </Pressable>
  )
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: colors.surface,
    borderRadius: radius.lg,
    padding: spacing.lg,
    borderWidth: 1,
    borderColor: colors.border,
  },
})
```

If Reanimated 3 is in the project, prefer spring press feedback over opacity — see `/animate` skill.

**Empty state:**
```tsx
import { Text, StyleSheet } from 'react-native'
import { type } from '@/constants/theme'

export function EmptyState({ message = 'nothing here yet.' }: { message?: string }) {
  return (
    <Text style={styles.message}>{message}</Text>
  )
}

const styles = StyleSheet.create({
  message: { ...type.caption, textAlign: 'center', paddingVertical: 40 },
})
// For breathing/ambient animation version, add Reanimated 3 and use the /animate skill pattern:
// opacity 0.3→0.6, 2800ms, Easing.inOut(Easing.sin), on useFocusEffect
```

---

## Supabase Integration

See `/supabase` skill for the full reference. The Expo-specific setup uses **SecureStore** (not AsyncStorage) so session tokens land in iOS Keychain / Android EncryptedSharedPreferences:

```ts
// lib/supabase.ts — motamo-app pattern
import 'react-native-url-polyfill/auto'
import { createClient } from '@supabase/supabase-js'
import * as SecureStore from 'expo-secure-store'

const SecureStoreAdapter = {
  getItem:    (key: string) => SecureStore.getItemAsync(key),
  setItem:    (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
}

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL ?? '',
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY ?? '',
  {
    auth: {
      storage: SecureStoreAdapter,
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

## Reanimated 3 Quick-Reference (when installed)

Reanimated 3 is not in the motamo-app baseline — add it when animation work requires it (`npx expo install react-native-reanimated react-native-gesture-handler`). See `/animate` skill for the full reference. The patterns you use most:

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

## React Native Skia — Creative Drawing on Mobile

For generative visuals, blur effects, image filters, and GPU-fragment shaders on mobile: use `@shopify/react-native-skia`. It runs the same Skia engine as Chrome — composites into the native view tree with no JS bridge per frame. Distinct from Reanimated 3: Skia handles per-pixel rendering; Reanimated handles layout/transform animation. They work together via `useSharedValueEffect` to bridge Reanimated values into Skia uniforms.

```bash
npx expo install @shopify/react-native-skia
```

Requires a development build (not Expo Go). The `/animate` skill has the full reference including:
- `RuntimeEffect` — SkSL shaders (GLSL-like, runs directly on the GPU)
- `Canvas`, `Circle`, `Path`, `Paint` — vector drawing
- `Blur`, `ColorMatrix`, `BlendMode` — image effects
- Bridging Reanimated `useSharedValue` → Skia `useValue` for animated shaders

Quick install check — if you're doing generative or photobooth-style effects on mobile, add this alongside Reanimated 3. If you only need layout/transform animation, Reanimated 3 alone is sufficient.

---

## PostHog Analytics (optional)

Add when analytics are needed. Not in the current motamo-app build by default.

```bash
npx expo install posthog-react-native
```

```tsx
// app/_layout.tsx — wrap Stack with PostHogProvider
import { PostHogProvider } from 'posthog-react-native'

<PostHogProvider apiKey={process.env.EXPO_PUBLIC_POSTHOG_KEY!} options={{ host: 'https://us.i.posthog.com' }}>
  <Stack ... />
</PostHogProvider>
```

```tsx
// In a component:
import { usePostHog } from 'posthog-react-native'

const posthog = usePostHog()
posthog.identify(user.id, { email: user.email })
posthog.capture('question_saved', { question_id: id, source: 'swipe' })
posthog.reset()  // on logout
// Screen views are captured automatically via PostHogProvider + Expo Router
```

---

## EAS Build / TestFlight

```bash
# Configure EAS (first time)
eas build:configure

# iOS builds
eas build --platform ios --profile preview      # ad hoc — internal team
eas build --platform ios --profile production   # App Store

# Android builds
eas build --platform android --profile preview      # APK — sideload for testing
eas build --platform android --profile production   # AAB — Google Play

# Both platforms at once
eas build --platform all --profile production

# Submit
eas submit --platform ios --latest      # TestFlight
eas submit --platform android --latest  # Google Play (needs service account JSON in EAS secrets)
```

`eas.json`:
```json
{
  "build": {
    "preview": {
      "distribution": "internal",
      "ios": { "simulator": false },
      "android": { "buildType": "apk" }
    },
    "production": {
      "ios": {
        "bundleIdentifier": "so.motamo.app"
      },
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

Bundle ID: `so.motamo.app` — set in `app.json` ios.bundleIdentifier and android.package, confirmed in EAS.

**Development builds with `expo-dev-client`** — custom dev client with native modules (required once you add any bare native code):

```bash
npx expo install expo-dev-client

# Build a development client (runs like Expo Go but includes your native modules)
eas build --profile development --platform ios

# Then run the dev server against that client:
npx expo start --dev-client
```

Add to `eas.json`:
```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    }
  }
}
```

---

## OTA Updates (`expo-updates`)

Ship JavaScript/asset fixes without a full app store submission. Only works for JS/TS changes — native code (new packages that need native modules, changed `app.json` plugins) always require a new binary build.

```bash
npx expo install expo-updates
eas update:configure   # adds runtimeVersion and channel config to app.json
```

**`app.json` additions (after configure):**
```json
{
  "expo": {
    "runtimeVersion": {
      "policy": "appVersion"
    },
    "updates": {
      "url": "https://u.expo.dev/<your-project-id>",
      "checkAutomatically": "ON_LOAD"
    }
  }
}
```

`runtimeVersion: { "policy": "appVersion" }` — runtime version auto-tracks `version` in `app.json`. Use `"sdkVersion"` policy if you bump Expo SDK between releases.

**Push an update:**
```bash
eas update --channel production --message "Fix question card spacing"
# Or target a preview channel for staged rollout:
eas update --channel preview --message "Test new animation"
```

**Check + apply updates in code (manual control):**

```tsx
// lib/updates.ts — check for update on foreground return, apply without blocking UI
import * as Updates from 'expo-updates'

export async function checkAndApplyUpdate() {
  if (__DEV__) return  // no OTA in dev
  try {
    const result = await Updates.checkForUpdateAsync()
    if (result.isAvailable) {
      await Updates.fetchUpdateAsync()
      // reloadAsync restarts the app immediately — only safe from a foreground-return check
      // (nothing mid-edit). For a gentler flow, skip it and show <UpdateBanner /> instead:
      // the fetched update is applied on next cold launch anyway.
      await Updates.reloadAsync()
    }
  } catch {
    // Network failure or no manifest — silent, don't crash
  }
}
```

```tsx
// app/_layout.tsx — trigger check on foreground return (not on every cold launch)
import { useEffect, useRef } from 'react'
import { AppState } from 'react-native'
import { checkAndApplyUpdate } from '@/lib/updates'

export default function RootLayout() {
  const appState = useRef(AppState.currentState)

  useEffect(() => {
    // Initial check a few seconds after launch (non-blocking)
    const timer = setTimeout(checkAndApplyUpdate, 3000)

    const sub = AppState.addEventListener('change', (nextState) => {
      if (appState.current !== 'active' && nextState === 'active') {
        checkAndApplyUpdate()
      }
      appState.current = nextState
    })

    return () => { clearTimeout(timer); sub.remove() }
  }, [])

  // ... rest of layout
}
```

**`useUpdates` hook — read update state reactively (for a "New version available" banner):**

```tsx
import { useUpdates, reloadAsync } from 'expo-updates'

function UpdateBanner() {
  const { isUpdateAvailable, isUpdatePending } = useUpdates()
  if (!isUpdateAvailable && !isUpdatePending) return null
  return (
    <Pressable onPress={() => reloadAsync()} style={styles.banner}>
      <Text style={styles.bannerText}>Update available — tap to reload</Text>
    </Pressable>
  )
}
```

| Scenario | Approach |
|----------|----------|
| Bug fixes / text / styling | OTA update — fast, no App Store review |
| New native module or changed plugin | New binary build required |
| `app.json` icon, splash, permissions | New binary build required |
| JS logic, Supabase queries, UI changes | OTA update |

Channels: map `development` → dev builds, `preview` → internal testing, `production` → live. Set `channel` in EAS build profiles:
```json
{
  "build": {
    "production": {
      "channel": "production"
    },
    "preview": {
      "channel": "preview",
      "distribution": "internal"
    }
  }
}
```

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

**Full screen layout — scroll content + fixed input bar (most common):**

```tsx
import Animated, { useAnimatedKeyboard, useAnimatedStyle } from 'react-native-reanimated'
import { useSafeAreaInsets } from 'react-native-safe-area-context'
import { ScrollView, StyleSheet, TextInput, View } from 'react-native'
import { colors, spacing } from '@/constants/theme'

// keyboard.height on iOS includes the home-indicator space.
// Math.max transitions smoothly: safe-area padding → full keyboard height.
function JournalScreen() {
  const keyboard = useAnimatedKeyboard()
  const insets = useSafeAreaInsets()

  const outerStyle = useAnimatedStyle(() => ({
    paddingBottom: Math.max(keyboard.height.value, insets.bottom),
  }))

  return (
    <Animated.View style={[styles.screen, outerStyle]}>
      <ScrollView style={{ flex: 1 }} keyboardShouldPersistTaps="handled">
        {/* questions / content */}
      </ScrollView>
      <View style={styles.inputRow}>
        <TextInput placeholder="reflect…" style={styles.input} />
      </View>
    </Animated.View>
  )
}

const styles = StyleSheet.create({
  screen:    { flex: 1, backgroundColor: colors.background },
  inputRow:  { paddingHorizontal: spacing.md, paddingVertical: spacing.sm,
               borderTopWidth: 1, borderTopColor: colors.border },
  input:     { fontFamily: 'TWKLausanne-400', fontSize: 15, color: colors.text },
})
```

**Input-only lift (modal / bottom sheet — no scroll list above):**

```tsx
function InputBar() {
  const keyboard = useAnimatedKeyboard()
  const insets = useSafeAreaInsets()
  // Subtract insets.bottom: bar is already above home indicator via SafeAreaView.
  // Without this it lifts too far by exactly one home-bar height.
  const style = useAnimatedStyle(() => ({
    transform: [{ translateY: -(Math.max(0, keyboard.height.value - insets.bottom)) }],
  }))
  return (
    <Animated.View style={[styles.bar, style]}>
      <TextInput placeholder="reflect…" />
    </Animated.View>
  )
}
```

| Pattern | Use when |
|---------|----------|
| `paddingBottom` on outer container | Full screen with scroll list above input (default choice) |
| `translateY` on input bar only | Modal / bottom sheet, no scroll content above |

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
- Data persists across app reinstalls on iOS (Keychain) — don't assume a fresh install means a signed-out user; clear on first launch if that matters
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
    shouldShowBanner: true,   // shouldShowAlert is deprecated (SDK 53+)
    shouldShowList: true,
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
  const notifListener = useRef<Notifications.EventSubscription | null>(null)
  const responseListener = useRef<Notifications.EventSubscription | null>(null)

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
| Notification doesn't appear in foreground | Set `shouldShowBanner: true` in `setNotificationHandler` |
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
| Fonts not loading on first render | `SplashScreen.preventAutoHideAsync()` + render background color `<View>` (not null) while loading |
| `reanimated 2 failed to create a worklet` | Missing Babel plugin — add `react-native-reanimated/plugin` LAST in babel.config.js |
| Supabase session lost on cold launch | Missing `SecureStoreAdapter` in auth config; ensure `detectSessionInUrl: false` |
| Supabase auth refresh keeps firing in background | Wire `AppState` to `supabase.auth.startAutoRefresh()` / `stopAutoRefresh()` (see supabase skill, Auth Patterns) |
| `window is not defined` | Add `import 'react-native-url-polyfill/auto'` before Supabase import |
| `KeyboardAvoidingView` glitches on iOS | Replace with `useAnimatedKeyboard()` from Reanimated 3 |
| `useAnimatedKeyboard` lifts bar too far | `keyboard.height` includes home-indicator space; subtract `insets.bottom` for `translateY` pattern, or use `Math.max(keyboard.height.value, insets.bottom)` for `paddingBottom` pattern |
| FlatList items all animate on first render | Wrap with `<LayoutAnimationConfig skipEntering>` |
| `perspective` has no effect in 3D transforms | Move `{ perspective: 1000 }` to FIRST item in transform array |
| Expo Router typed routes not working | Add `"experiments": { "typedRoutes": true }` to app.json |
| iOS build fails on encryption | `ITSAppUsesNonExemptEncryption: false` in app.json `infoPlist` |
| `.otf` fonts not loading | Expo 56 supports .otf — ensure `expo-font` plugin is in `app.json` plugins array |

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
