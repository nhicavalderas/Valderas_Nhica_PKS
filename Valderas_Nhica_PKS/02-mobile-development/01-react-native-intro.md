# React Native Introduction

> A comprehensive reference for React Native architecture, core components, and foundational patterns.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Metro Bundler](#metro-bundler)
3. [JS Bridge vs JSI](#js-bridge-vs-jsi)
4. [Native Modules](#native-modules)
5. [Core Components](#core-components)
6. [Props vs State](#props-vs-state)
7. [useState and useEffect Hooks](#usestate-and-useeffect-hooks)
8. [StyleSheet API](#stylesheet-api)
9. [Platform-Specific Code](#platform-specific-code)
10. [External References](#external-references)

---

## Architecture Overview

React Native bridges JavaScript and native platform code, allowing a single codebase to target both iOS and Android.

```
┌──────────────────────────────────────────────┐
│               JavaScript Thread              │
│   React Component Tree → Layout Engine       │
│               (Yoga / Flexbox)               │
└────────────────────┬─────────────────────────┘
                     │  Bridge / JSI
┌────────────────────▼─────────────────────────┐
│               Native Thread                  │
│   iOS UIKit / Android View System            │
│   Native Modules (Camera, FS, BT…)           │
└──────────────────────────────────────────────┘
```

**Key threads:**

| Thread | Responsibility |
|---|---|
| JS Thread | Runs your JavaScript/TypeScript business logic |
| UI Thread | Renders native views, handles gestures |
| Shadow Thread | Calculates layout with Yoga engine |
| Native Module Thread | Handles async native calls |

---

## Metro Bundler

Metro is React Native's JavaScript bundler — analogous to webpack for web.

**What Metro does:**
- Resolves module dependencies across your project
- Transforms TypeScript/JSX → plain JavaScript via Babel
- Serves a live bundle over HTTP during development (hot reload)
- Produces an optimized bundle for production builds

```
Source Files (.tsx, .ts, .jsx)
        │
        ▼
   Metro Resolver
   (finds imports)
        │
        ▼
   Babel Transform
   (TS → JS, JSX → React.createElement)
        │
        ▼
   Hermes / V8 Engine
   (executes bundle)
```

**Common Metro config (`metro.config.js`):**

```js
const { getDefaultConfig } = require('expo/metro-config');

const config = getDefaultConfig(__dirname);

// Add SVG transformer support
config.transformer.babelTransformerPath = require.resolve(
  'react-native-svg-transformer'
);
config.resolver.assetExts = config.resolver.assetExts.filter(
  ext => ext !== 'svg'
);
config.resolver.sourceExts.push('svg');

module.exports = config;
```

**Useful Metro flags:**

```bash
# Clear cache and restart
npx expo start --clear

# Specify port
npx expo start --port 8082
```

---

## JS Bridge vs JSI

Understanding the communication layer between JS and native code is crucial for performance.

### The Old Bridge (Legacy Architecture)

```
JS Thread                    Native Thread
    │                              │
    │── JSON serialized message ──►│
    │                              │ (async, batched)
    │◄─ JSON serialized response ──│
```

**Problems with the Bridge:**
- All data must be **JSON-serialized**, causing overhead
- Communication is **asynchronous** and **batched** — no synchronous native calls
- Large payloads (images, buffers) are expensive to cross the bridge

### JSI — JavaScript Interface (New Architecture)

```
JS Thread (Hermes)           Native Thread
    │                              │
    │── Direct C++ function call ──►│
    │   (no serialization)          │
    │◄─────────── return ──────────│
```

**JSI advantages:**

| Feature | Bridge | JSI |
|---|---|---|
| Serialization | JSON (slow) | None (C++ direct) |
| Call type | Async only | Sync + Async |
| Memory sharing | Copies | Shared references |
| Performance | Moderate | High |

**New Architecture components:**
- **JSI** — low-level C++ interface
- **Fabric** — new rendering system replacing the old UIManager
- **TurboModules** — lazy-loaded native modules via JSI
- **Codegen** — auto-generates type-safe native bindings from TypeScript specs

---

## Native Modules

Native Modules expose platform APIs not available in JavaScript.

### Consuming an Existing Native Module

```typescript
import { NativeModules } from 'react-native';

const { CalendarModule } = NativeModules;

// Call a native method
CalendarModule.createCalendarEvent('Meeting', 'Conference Room A');
```

### Writing a Custom Native Module (iOS — Objective-C)

```objc
// CalendarModule.h
#import <React/RCTBridgeModule.h>

@interface CalendarModule : NSObject <RCTBridgeModule>
@end

// CalendarModule.m
@implementation CalendarModule

RCT_EXPORT_MODULE();

RCT_EXPORT_METHOD(createCalendarEvent:(NSString *)title
                  location:(NSString *)location) {
  NSLog(@"Creating calendar event %@ at %@", title, location);
}

@end
```

### Writing a Custom Native Module (Android — Kotlin)

```kotlin
class CalendarModule(reactContext: ReactApplicationContext) :
  ReactContextBaseJavaModule(reactContext) {

  override fun getName() = "CalendarModule"

  @ReactMethod
  fun createCalendarEvent(title: String, location: String) {
    Log.d("CalendarModule", "Creating event: $title at $location")
  }
}
```

### TurboModule (New Architecture)

```typescript
// NativeCalendarModule.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  createCalendarEvent(title: string, location: string): void;
}

export default TurboModuleRegistry.getEnforcing<Spec>('CalendarModule');
```

---

## Core Components

React Native provides cross-platform UI primitives that map to native views.

| RN Component | iOS Equivalent | Android Equivalent |
|---|---|---|
| `<View>` | `UIView` | `android.view.View` |
| `<Text>` | `UILabel` | `TextView` |
| `<Image>` | `UIImageView` | `ImageView` |
| `<ScrollView>` | `UIScrollView` | `ScrollView` |
| `<FlatList>` | `UICollectionView` | `RecyclerView` |
| `<TextInput>` | `UITextField` | `EditText` |
| `<Pressable>` | `UIButton (gesture)` | `TouchableView` |

### View

The fundamental building block — equivalent to a `<div>`.

```tsx
import { View, StyleSheet } from 'react-native';

export default function Card() {
  return (
    <View style={styles.card}>
      {/* children */}
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    flex: 1,
    backgroundColor: '#fff',
    borderRadius: 8,
    padding: 16,
    shadowColor: '#000',
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3, // Android shadow
  },
});
```

### Text

All text **must** be inside a `<Text>` component.

```tsx
import { Text, StyleSheet } from 'react-native';

export default function Heading({ title }: { title: string }) {
  return <Text style={styles.h1}>{title}</Text>;
}

const styles = StyleSheet.create({
  h1: {
    fontSize: 28,
    fontWeight: '700',
    color: '#1a1a1a',
    lineHeight: 36,
  },
});
```

### ScrollView vs FlatList

| Feature | `ScrollView` | `FlatList` |
|---|---|---|
| Best for | Short, known-length lists | Long or infinite lists |
| Rendering | Renders all children at once | Lazy / windowed rendering |
| Memory | High for long lists | Efficient (recycles cells) |
| Built-in features | Basic | Pull-to-refresh, separators |

```tsx
// FlatList example
import { FlatList, Text, View } from 'react-native';

type Item = { id: string; title: string };

const DATA: Item[] = [
  { id: '1', title: 'First Item' },
  { id: '2', title: 'Second Item' },
];

export default function MyList() {
  return (
    <FlatList
      data={DATA}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <View>
          <Text>{item.title}</Text>
        </View>
      )}
      ItemSeparatorComponent={() => <View style={{ height: 1, backgroundColor: '#eee' }} />}
      onEndReached={() => { /* load more */ }}
      onEndReachedThreshold={0.5}
    />
  );
}
```

### TextInput

```tsx
import { useState } from 'react';
import { TextInput, StyleSheet } from 'react-native';

export default function SearchBar() {
  const [query, setQuery] = useState('');

  return (
    <TextInput
      style={styles.input}
      value={query}
      onChangeText={setQuery}
      placeholder="Search…"
      placeholderTextColor="#999"
      autoCapitalize="none"
      autoCorrect={false}
      returnKeyType="search"
      onSubmitEditing={() => console.log('Search:', query)}
    />
  );
}

const styles = StyleSheet.create({
  input: {
    height: 44,
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    paddingHorizontal: 12,
    fontSize: 16,
  },
});
```

### Pressable

Preferred over `TouchableOpacity` for custom press interactions.

```tsx
import { Pressable, Text, StyleSheet } from 'react-native';

export default function Button({
  label,
  onPress,
}: {
  label: string;
  onPress: () => void;
}) {
  return (
    <Pressable
      onPress={onPress}
      style={({ pressed }) => [
        styles.button,
        pressed && styles.buttonPressed,
      ]}
    >
      <Text style={styles.label}>{label}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#6200ee',
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 8,
  },
  buttonPressed: {
    opacity: 0.75,
    transform: [{ scale: 0.98 }],
  },
  label: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
    textAlign: 'center',
  },
});
```

---

## Props vs State

| Concept | Props | State |
|---|---|---|
| Ownership | Passed from parent | Owned by the component |
| Mutability | Read-only (immutable) | Mutable (via setter) |
| Re-render trigger | Parent re-renders | `setState` / `useState` call |
| Use case | Configuration / data | UI interactions, async data |

```tsx
// Props — passed from parent, read-only inside child
type AvatarProps = {
  uri: string;
  size?: number;  // optional prop with default
};

function Avatar({ uri, size = 48 }: AvatarProps) {
  // ❌ Cannot mutate props: uri = 'other' — error!
  return <Image source={{ uri }} style={{ width: size, height: size, borderRadius: size / 2 }} />;
}

// State — owned by the component, triggers re-render
function Counter() {
  const [count, setCount] = useState(0);  // own state

  return (
    <Pressable onPress={() => setCount(c => c + 1)}>
      <Text>Count: {count}</Text>
    </Pressable>
  );
}
```

---

## useState and useEffect Hooks

### useState

```tsx
import { useState } from 'react';

// Simple value
const [isLoading, setIsLoading] = useState(false);

// Object state — always spread to avoid mutation
const [user, setUser] = useState({ name: '', email: '' });
const updateName = (name: string) =>
  setUser(prev => ({ ...prev, name }));

// Functional update — safe when new state depends on old
const [count, setCount] = useState(0);
const increment = () => setCount(prev => prev + 1);
```

### useEffect

```tsx
import { useEffect, useState } from 'react';

function UserProfile({ userId }: { userId: string }) {
  const [profile, setProfile] = useState(null);

  // 1. Run once on mount (empty dep array)
  useEffect(() => {
    console.log('Component mounted');
    return () => console.log('Component unmounted'); // cleanup
  }, []);

  // 2. Run when userId changes
  useEffect(() => {
    let cancelled = false; // prevent state update after unmount

    async function fetchProfile() {
      const data = await getUser(userId);
      if (!cancelled) setProfile(data);
    }

    fetchProfile();
    return () => { cancelled = true; };
  }, [userId]);

  // 3. Run on every render (no dep array — usually avoid)
  useEffect(() => {
    console.log('Rendered');
  });
}
```

**Dependency array rules:**

| Dep Array | Effect Runs |
|---|---|
| Omitted | After every render |
| `[]` | Once on mount only |
| `[a, b]` | On mount + when `a` or `b` changes |

---

## StyleSheet API

`StyleSheet.create()` validates styles at build time and optimises IDs for performance.

```tsx
import { StyleSheet, View, Text } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#f5f5f5',
  },
  card: {
    width: '90%',
    padding: 16,
    backgroundColor: '#ffffff',
    borderRadius: 12,
    // iOS shadow
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.08,
    shadowRadius: 4,
    // Android shadow
    elevation: 4,
  },
  title: {
    fontSize: 20,
    fontWeight: '700',
    marginBottom: 8,
  },
});

// Composing styles
function MyCard({ highlight }: { highlight: boolean }) {
  return (
    <View style={[styles.card, highlight && { borderColor: '#6200ee', borderWidth: 2 }]}>
      <Text style={styles.title}>Hello</Text>
    </View>
  );
}
```

**Common Flexbox layout properties:**

| Property | Values | Notes |
|---|---|---|
| `flex` | number | Proportion of available space |
| `flexDirection` | `row` \| `column` | Default is `column` (unlike web) |
| `alignItems` | `flex-start` \| `center` \| `flex-end` \| `stretch` | Cross-axis alignment |
| `justifyContent` | `flex-start` \| `center` \| `flex-end` \| `space-between` | Main-axis distribution |
| `flexWrap` | `wrap` \| `nowrap` | Whether items wrap to next line |
| `gap` | number | Spacing between children (RN 0.71+) |

---

## Platform-Specific Code

### Platform Module

```tsx
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  shadow: {
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.15,
        shadowRadius: 4,
      },
      android: {
        elevation: 4,
      },
    }),
  },
  header: {
    paddingTop: Platform.OS === 'ios' ? 44 : 24,
    backgroundColor: Platform.OS === 'android' ? '#6200ee' : '#fff',
  },
});

// Version checks
if (Platform.OS === 'ios' && parseInt(Platform.Version as string, 10) >= 16) {
  // iOS 16+ feature
}
```

### Platform-Specific File Extensions

Create two files and React Native will automatically pick the right one:

```
components/
  Button.ios.tsx      ← used on iOS
  Button.android.tsx  ← used on Android
  Button.tsx          ← fallback for other platforms (web)
```

```tsx
// Button.ios.tsx
export default function Button({ label }: { label: string }) {
  return (
    <Pressable style={{ backgroundColor: '#007AFF' }}>
      <Text>{label}</Text>
    </Pressable>
  );
}

// Button.android.tsx
export default function Button({ label }: { label: string }) {
  return (
    <Pressable style={{ backgroundColor: '#6200ee' }} android_ripple={{ color: '#3700b3' }}>
      <Text>{label}</Text>
    </Pressable>
  );
}
```

### Checking Platform in Logic

```tsx
import { Platform, Linking } from 'react-native';

async function openSettings() {
  if (Platform.OS === 'ios') {
    await Linking.openURL('app-settings:');
  } else {
    await Linking.openSettings();
  }
}
```

---

## External References

1. [React Native Official Docs](https://reactnative.dev/docs/getting-started) — Complete API reference and guides
2. [React Native New Architecture](https://reactnative.dev/docs/the-new-architecture/landing-page) — JSI, Fabric, TurboModules deep-dive
3. [Metro Bundler Documentation](https://metrobundler.dev/) — Configuration and internals

---

*[← Back to README](../README.md)*
