# React Native Wait Navigation

> [!WARNING]
> **This package is deprecated and no longer maintained.**
> React Navigation already tells you when the first screen is on screen. Use `screenListeners` with the `transitionEnd` event instead; see [Migration](#migration).

## Migration

`useWaitNavigation` polled the navigation ref until it had a state. The `transitionEnd` event does the same job without polling: it fires when a screen finishes its transition, including the first screen of the app.

### Before

```tsx
import { createRef } from 'react';
import { NavigationContainer, NavigationContainerRef } from '@react-navigation/native';
import { useWaitNavigation } from 'react-native-wait-navigation';

export const navigationRef = createRef<NavigationContainerRef>();

export default function App() {
  useWaitNavigation(navigationRef, () => {
    closeSplashScreen();
  });

  return (
    <NavigationContainer ref={navigationRef}>
      {/* Rest of your app code */}
    </NavigationContainer>
  );
}
```

### After

```tsx
import { useRef } from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

const Stack = createNativeStackNavigator();

export default function App() {
  const isNavigationReady = useRef(false);

  return (
    <NavigationContainer>
      <Stack.Navigator
        screenListeners={({ route }) => ({
          transitionEnd: (event) => {
            if (event.data.closing || isNavigationReady.current) return;

            isNavigationReady.current = true;
            closeSplashScreen();
          },
        })}
      >
        <Stack.Screen name="Home" component={HomeScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

- `transitionEnd` fires for every screen, so the ref makes the handler run only once, on the first screen.
- `event.data.closing` is `true` when a screen is going away; skip those.
- `route` is the screen that finished its transition. Check `route.name` if you want to wait for a specific screen.
- This is the native stack navigator (`@react-navigation/native-stack`). With Expo Router, pass the same `screenListeners` prop to `<Stack />`.

Then remove the package:

```bash
npm uninstall react-native-wait-navigation
```

## Legacy usage

```bash
npm i react-native-wait-navigation
```

```tsx
import { useWaitNavigation } from 'react-native-wait-navigation';

useWaitNavigation(navigationRef, () => {
  closeSplashScreen();
});
```
