# Expo Ecosystem

> A comprehensive reference for Expo tools, SDK modules, routing, and build infrastructure.

---

## Table of Contents

1. [Expo Go vs Development Builds](#expo-go-vs-development-builds)
2. [expo-router — File-Based Routing](#expo-router--file-based-routing)
3. [EAS Build](#eas-build)
4. [EAS Submit](#eas-submit)
5. [Expo SDK Modules](#expo-sdk-modules)
6. [app.json and app.config.js Configuration](#appjson-and-appconfigjs-configuration)
7. [Development vs Production Builds](#development-vs-production-builds)
8. [External References](#external-references)

---

## Expo Go vs Development Builds

| Feature | Expo Go | Development Build |
|---|---|---|
| Setup effort | None (scan QR) | Requires building a custom client |
| Custom native code | ❌ Not supported | ✅ Fully supported |
| Native modules | Expo SDK only | Any npm or custom module |
| Debugging | Expo DevTools | Full native debugger access |
| Best for | Prototyping, learning | Production-ready apps |
| OTA updates | ✅ | ✅ |

### When to Switch from Expo Go to Dev Build

Switch when you need:
- A native module not in the Expo SDK (e.g., Stripe, Bluetooth)
- Custom app icon / splash screen in development
- Native configuration changes (entitlements, permissions)
- React Native New Architecture enabled

### Creating a Development Build

```bash
# Install EAS CLI globally
npm install -g eas-cli

# Log in to your Expo account
eas login

# Configure the project
eas build:configure

# Build a dev client for iOS simulator
eas build --profile development --platform ios

# Build for Android device
eas build --profile development --platform android
```

---

## expo-router — File-Based Routing

expo-router brings Next.js-style file-based routing to React Native.

### Directory Structure

```
app/
├── _layout.tsx          ← Root layout (navigation shell)
├── index.tsx            ← "/" route (home screen)
├── about.tsx            ← "/about" route
├── (tabs)/              ← Tab group (parentheses = layout group)
│   ├── _layout.tsx      ← Tab bar configuration
│   ├── index.tsx        ← "/", first tab
│   └── profile.tsx      ← "/profile", second tab
├── (auth)/
│   ├── _layout.tsx      ← Auth layout (no header)
│   ├── login.tsx        ← "/login"
│   └── register.tsx     ← "/register"
└── users/
    ├── index.tsx         ← "/users"
    └── [id].tsx          ← "/users/:id" (dynamic segment)
```

### Root Layout

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: 'Home' }} />
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen
        name="modal"
        options={{ presentation: 'modal', title: 'Modal' }}
      />
    </Stack>
  );
}
```

### Tab Layout

```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';

export default function TabLayout() {
  return (
    <Tabs
      screenOptions={{
        tabBarActiveTintColor: '#6200ee',
        tabBarStyle: { backgroundColor: '#fff' },
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="home-outline" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="profile"
        options={{
          title: 'Profile',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="person-outline" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

### Navigation

```tsx
import { router, useLocalSearchParams, Link } from 'expo-router';

// Declarative navigation
<Link href="/about">Go to About</Link>
<Link href={{ pathname: '/users/[id]', params: { id: '42' } }}>
  View User 42
</Link>

// Imperative navigation
router.push('/profile');
router.replace('/login');  // replace current screen (no back)
router.back();

// Dynamic route — reading params
function UserDetail() {
  const { id } = useLocalSearchParams<{ id: string }>();
  return <Text>User ID: {id}</Text>;
}
```

---

## EAS Build

Expo Application Services (EAS) Build provides cloud builds for iOS and Android.

### eas.json Configuration

```json
{
  "cli": {
    "version": ">= 10.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": {
        "simulator": true
      }
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "android": {
        "buildType": "app-bundle"
      },
      "ios": {
        "resourceClass": "m-medium"
      }
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "your@email.com",
        "ascAppId": "1234567890",
        "appleTeamId": "ABCDEF1234"
      },
      "android": {
        "serviceAccountKeyPath": "./service-account.json",
        "track": "production"
      }
    }
  }
}
```

### Build Commands

```bash
# Build for both platforms
eas build --platform all --profile production

# Build for iOS only
eas build --platform ios --profile production

# Build for Android only
eas build --platform android --profile production

# List recent builds
eas build:list

# View build details
eas build:view <build-id>

# Download build artifact
eas build:download <build-id>
```

### Build Process Flow

```
Local machine                   EAS Cloud
     │                               │
     │── eas build ────────────────► │
     │   (uploads source + config)   │
     │                               │── Install dependencies
     │                               │── Run prebuild (if managed)
     │                               │── Compile native code
     │                               │── Sign with certificates
     │                               │── Upload to CDN
     │                               │
     │◄── Build URL / artifact ──────│
```

---

## EAS Submit

EAS Submit automates uploading builds to app stores.

```bash
# Submit latest iOS build
eas submit --platform ios --latest

# Submit specific build
eas submit --platform ios --id <build-id>

# Submit Android AAB
eas submit --platform android --latest

# Submit both platforms
eas submit --platform all --latest
```

**iOS requirements:**
- Apple Developer account (\$99/year)
- App Store Connect app record created
- `ascAppId` set in `eas.json`

**Android requirements:**
- Google Play Developer account (\$25 one-time)
- App created in Google Play Console
- Service account JSON key with release permissions

---

## Expo SDK Modules

### Camera (`expo-camera`)

```bash
npx expo install expo-camera
```

```tsx
import { CameraView, CameraType, useCameraPermissions } from 'expo-camera';
import { useState } from 'react';
import { Button, Text, View } from 'react-native';

export default function CameraScreen() {
  const [facing, setFacing] = useState<CameraType>('back');
  const [permission, requestPermission] = useCameraPermissions();

  if (!permission) return <View />;

  if (!permission.granted) {
    return (
      <View>
        <Text>Camera permission required</Text>
        <Button title="Grant Permission" onPress={requestPermission} />
      </View>
    );
  }

  return (
    <CameraView style={{ flex: 1 }} facing={facing}>
      <Button
        title="Flip Camera"
        onPress={() => setFacing(f => f === 'back' ? 'front' : 'back')}
      />
    </CameraView>
  );
}
```

### Notifications (`expo-notifications`)

```bash
npx expo install expo-notifications expo-device
```

```tsx
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';

// Configure notification handler
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
    shouldShowBanner: true,
    shouldShowList: true,
  }),
});

async function registerForPushNotifications() {
  if (!Device.isDevice) return null; // Must use physical device

  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') return null;

  const token = await Notifications.getExpoPushTokenAsync({
    projectId: 'your-project-id', // from app.json extra.eas.projectId
  });

  return token.data;
}

// Send a local notification
await Notifications.scheduleNotificationAsync({
  content: {
    title: 'Reminder',
    body: 'Don't forget your daily check-in!',
    data: { screen: 'home' },
  },
  trigger: {
    type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL,
    seconds: 60,
    repeats: false,
  },
});
```

### Location (`expo-location`)

```bash
npx expo install expo-location
```

```tsx
import * as Location from 'expo-location';

async function getCurrentLocation() {
  const { status } = await Location.requestForegroundPermissionsAsync();

  if (status !== 'granted') {
    throw new Error('Location permission denied');
  }

  const location = await Location.getCurrentPositionAsync({
    accuracy: Location.Accuracy.High,
  });

  return {
    lat: location.coords.latitude,
    lng: location.coords.longitude,
  };
}

// Watch position changes
const subscription = await Location.watchPositionAsync(
  { accuracy: Location.Accuracy.Balanced, timeInterval: 5000 },
  (location) => {
    console.log('New position:', location.coords);
  }
);

// Stop watching
subscription.remove();
```

---

## app.json and app.config.js Configuration

### app.json (Static config)

```json
{
  "expo": {
    "name": "My App",
    "slug": "my-app",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "automatic",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "updates": {
      "fallbackToCacheTimeout": 0,
      "url": "https://u.expo.dev/your-project-id"
    },
    "assetBundlePatterns": ["**/*"],
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.yourcompany.myapp",
      "buildNumber": "1",
      "infoPlist": {
        "NSCameraUsageDescription": "Used to scan QR codes",
        "NSLocationWhenInUseUsageDescription": "Used to show nearby locations"
      }
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.yourcompany.myapp",
      "versionCode": 1,
      "permissions": [
        "android.permission.CAMERA",
        "android.permission.ACCESS_FINE_LOCATION"
      ]
    },
    "web": {
      "favicon": "./assets/favicon.png"
    },
    "extra": {
      "eas": {
        "projectId": "your-eas-project-id"
      }
    },
    "plugins": [
      "expo-router",
      "expo-camera",
      [
        "expo-notifications",
        {
          "icon": "./assets/notification-icon.png",
          "color": "#6200ee"
        }
      ]
    ]
  }
}
```

### app.config.js (Dynamic config)

Use when config values come from environment variables or need runtime logic:

```js
// app.config.js
export default ({ config }) => ({
  ...config,
  name: process.env.APP_ENV === 'production' ? 'My App' : 'My App (Dev)',
  ios: {
    ...config.ios,
    bundleIdentifier:
      process.env.APP_ENV === 'production'
        ? 'com.yourcompany.myapp'
        : 'com.yourcompany.myapp.dev',
  },
  android: {
    ...config.android,
    package:
      process.env.APP_ENV === 'production'
        ? 'com.yourcompany.myapp'
        : 'com.yourcompany.myapp.dev',
  },
  extra: {
    apiUrl: process.env.API_URL ?? 'https://api.example.com',
    eas: {
      projectId: process.env.EAS_PROJECT_ID,
    },
  },
});
```

**Accessing `extra` values in app code:**

```tsx
import Constants from 'expo-constants';

const apiUrl = Constants.expoConfig?.extra?.apiUrl;
```

---

## Development vs Production Builds

### Build Lifecycle

```
Development Build           Preview Build             Production Build
       │                         │                          │
   Dev server                Internal testing         App Store / Play Store
   Hot reload                 No dev server             Hermes optimized
   JS debugger                APK / Ad-hoc IPA          AAB / signed IPA
   Extra logging              Staging API               Production API
```

### Environment Strategy

```bash
# .env.development
API_URL=https://api.dev.example.com
APP_ENV=development

# .env.preview
API_URL=https://api.staging.example.com
APP_ENV=preview

# .env.production
API_URL=https://api.example.com
APP_ENV=production
```

```bash
# Build with specific env
APP_ENV=production eas build --profile production --platform ios
```

### Hermes JavaScript Engine

| Feature | JavaScriptCore (legacy) | Hermes (default since SDK 48) |
|---|---|---|
| Startup time | Slower (JIT) | Faster (pre-compiled bytecode) |
| Memory use | Higher | Lower |
| Debugging | Chrome DevTools | React Native DevTools |
| OTA compatibility | Full | Full |

---

## External References

1. [Expo Documentation](https://docs.expo.dev/) — Official guides for all Expo SDK modules and tooling
2. [EAS Build Documentation](https://docs.expo.dev/build/introduction/) — Cloud build configuration and workflows
3. [expo-router Docs](https://expo.github.io/router/docs/) — File-based routing API reference

---

*[← Back to README](../README.md)*
