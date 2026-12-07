# Interactive Media

> Interactive design turns passive users into engaged participants. This document covers gamification, quiz/flashcard UI patterns, micro-interactions, animation principles, and Lottie animations in React Native.

---

## Table of Contents
1. [Gamification Elements](#1-gamification-elements)
2. [Quiz & Flashcard UI — State Machine Thinking](#2-quiz--flashcard-ui--state-machine-thinking)
3. [Micro-Interactions](#3-micro-interactions)
4. [Animation Principles](#4-animation-principles)
5. [Lottie Animations in React Native](#5-lottie-animations-in-react-native)
6. [External References](#external-references)

---

## 1. Gamification Elements

Gamification applies game mechanics to non-game contexts to drive motivation, habit formation, and retention.

### Core Elements

| Element | Description | Design Notes |
|---|---|---|
| **Points (XP)** | Numeric reward for completing actions | Show immediately on action; animate the increment |
| **Badges** | Visual achievements for milestones | Use distinct icons; show locked/unlocked states |
| **Leaderboard** | Ranking among peers | Show user's rank prominently; use weekly resets to maintain competition |
| **Progress Bar** | Visual completion indicator for goals | Always show % or n/total; never leave bar empty on start |
| **Streaks** | Consecutive-day activity tracker | Show flame/counter; warn users before streak breaks |
| **Levels** | Tiered advancement system | Unlock perks at each level; show XP needed for next level |

### Points System Design

```
User Action          →  XP Awarded   →  Visual Feedback
──────────────────────────────────────────────────────────
Complete a lesson         +10 XP     → "+10 XP" float-up animation
Pass a quiz               +25 XP     → Confetti burst + XP counter
Daily login               +5 XP      → Streak flame grows
Streak milestone (7 days) +50 XP     → Special badge unlocked
Refer a friend            +100 XP    → Level-up celebration
```

### Progress Bar Component (React Native)

```typescript
import { View, Text, StyleSheet, Animated } from 'react-native';
import { useEffect, useRef } from 'react';

interface ProgressBarProps {
  progress: number;  // 0 to 1
  label?: string;
  color?: string;
}

export function ProgressBar({ progress, label, color = '#4F46E5' }: ProgressBarProps) {
  const animatedWidth = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    Animated.timing(animatedWidth, {
      toValue: progress,
      duration: 600,
      useNativeDriver: false,
    }).start();
  }, [progress]);

  const widthInterpolation = animatedWidth.interpolate({
    inputRange: [0, 1],
    outputRange: ['0%', '100%'],
  });

  return (
    <View style={styles.container}>
      {label && <Text style={styles.label}>{label}</Text>}
      <View style={styles.track}>
        <Animated.View style={[styles.fill, { width: widthInterpolation, backgroundColor: color }]} />
      </View>
      <Text style={styles.percent}>{Math.round(progress * 100)}%</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { gap: 6 },
  label:     { fontSize: 14, color: '#64748B' },
  track:     { height: 8, backgroundColor: '#E2E8F0', borderRadius: 4, overflow: 'hidden' },
  fill:      { height: '100%', borderRadius: 4 },
  percent:   { fontSize: 12, color: '#94A3B8', textAlign: 'right' },
});
```

### Streak Component Logic

```typescript
interface StreakState {
  currentStreak: number;
  lastActivityDate: string; // ISO date string
  longestStreak: number;
}

function calculateStreak(state: StreakState): StreakState {
  const today = new Date().toISOString().split('T')[0];
  const yesterday = new Date(Date.now() - 86400000).toISOString().split('T')[0];

  if (state.lastActivityDate === today) {
    return state; // Already logged today
  } else if (state.lastActivityDate === yesterday) {
    const newStreak = state.currentStreak + 1;
    return {
      currentStreak: newStreak,
      lastActivityDate: today,
      longestStreak: Math.max(newStreak, state.longestStreak),
    };
  } else {
    // Streak broken
    return { currentStreak: 1, lastActivityDate: today, longestStreak: state.longestStreak };
  }
}
```

---

## 2. Quiz & Flashcard UI — State Machine Thinking

Thinking in **states** clarifies UI behavior and prevents impossible transitions.

### Quiz State Machine

```
                    [Start Quiz]
                         │
                         ▼
                   ┌─────────────┐
              ┌───►│  QUESTION   │◄──────────────────┐
              │    └──────┬──────┘                   │
              │           │ User selects answer       │
              │           ▼                           │
              │    ┌─────────────┐                   │
              │    │  ANSWERED   │                   │
              │    │(show result)│                   │
              │    └──────┬──────┘                   │
              │           │ "Next" pressed            │
              │           ▼                           │
              │    < More questions? > ──Yes──────────┘
              │           │
              │          No
              │           ▼
              │    ┌─────────────┐
              └────│   REVIEW    │ (show wrong answers)
                   └──────┬──────┘
                          │ "Retry Wrong" or "Finish"
                          ▼
                   ┌─────────────┐
                   │  COMPLETED  │ (score + XP screen)
                   └─────────────┘
```

### Quiz Component (TypeScript + React)

```typescript
type QuizState = 'idle' | 'question' | 'answered' | 'review' | 'completed';

interface Question {
  id: string;
  text: string;
  options: string[];
  correctIndex: number;
}

interface QuizStore {
  state: QuizState;
  questions: Question[];
  currentIndex: number;
  selectedIndex: number | null;
  score: number;
  wrongIds: string[];
}

// State transitions
function transition(store: QuizStore, action: string): QuizStore {
  switch (store.state) {
    case 'question':
      if (action === 'SELECT_ANSWER') return { ...store, state: 'answered' };
      break;
    case 'answered':
      if (action === 'NEXT') {
        const isLast = store.currentIndex === store.questions.length - 1;
        return isLast
          ? { ...store, state: 'review' }
          : { ...store, state: 'question', currentIndex: store.currentIndex + 1, selectedIndex: null };
      }
      break;
    case 'review':
      if (action === 'FINISH') return { ...store, state: 'completed' };
      break;
  }
  return store;
}
```

### Flashcard State Machine

```
   ┌──────────┐   flip()   ┌──────────┐
   │  FRONT   │ ─────────► │   BACK   │
   │ (question)│ ◄───────── │(answer)  │
   └──────────┘   flip()   └──────────┘
        │                        │
   swipe left               swipe right
        │                        │
        ▼                        ▼
   [HARD / Again]           [EASY / Got it]
        │                        │
        └────────────┬───────────┘
                     ▼
              < More cards? >
              Yes → next card
              No  → SESSION_COMPLETE
```

---

## 3. Micro-Interactions

Micro-interactions are subtle animations that communicate feedback and delight users.

| Trigger | Feedback | Implementation |
|---|---|---|
| Button click | Scale down 0.97 on press | `transform: scale(0.97)` on `:active` |
| Form submit success | Checkmark appears, button turns green | State change + CSS transition |
| Toggle switch | Smooth thumb slide | CSS `transition: transform 200ms ease` |
| Like / heart | Burst animation + color fill | Lottie or CSS keyframe |
| Loading | Skeleton pulse | CSS `@keyframes shimmer` |
| Error shake | Horizontal shake animation | `@keyframes shake` on input |

### CSS Micro-Interaction Examples

```css
/* Button press */
.btn:active {
  transform: scale(0.97);
  transition: transform 100ms ease;
}

/* Shake on error */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%, 60% { transform: translateX(-8px); }
  40%, 80% { transform: translateX(8px); }
}
.input--error {
  animation: shake 400ms ease;
}

/* Skeleton shimmer */
@keyframes shimmer {
  0%   { background-position: -200px 0; }
  100% { background-position: calc(200px + 100%) 0; }
}
.skeleton {
  background: linear-gradient(90deg, #e2e8f0 25%, #f1f5f9 50%, #e2e8f0 75%);
  background-size: 200px 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
}

/* Toggle switch */
.toggle__thumb {
  transform: translateX(0);
  transition: transform 200ms cubic-bezier(0.4, 0, 0.2, 1);
}
.toggle[data-checked="true"] .toggle__thumb {
  transform: translateX(24px);
}
```

---

## 4. Animation Principles

### Easing Curves

| Curve | CSS Value | Use Case |
|---|---|---|
| **Linear** | `linear` | Progress bars, loading indicators |
| **Ease** | `ease` | Default; gentle acceleration + deceleration |
| **Ease In** | `ease-in` | Elements exiting the screen |
| **Ease Out** | `ease-out` | Elements entering the screen |
| **Ease In-Out** | `ease-in-out` | Transitions between two states |
| **Spring** | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Bouncy, playful, organic feel |

```
Linear:     ────────────────────────
Ease:       ────────────────────────  (gentle)
Ease-In:       ──────────────────── (slow start)
Ease-Out:   ──────────────────      (slow end)
Spring:     ──────────────────────── (overshoots, then settles)
```

### Duration Guidelines

| Animation Type | Duration | Reasoning |
|---|---|---|
| Micro-interaction (hover, press) | 100 – 150ms | Must feel instant |
| UI element enter/exit | 200 – 300ms | Noticeable but not slow |
| Page/screen transition | 300 – 500ms | Context change needs time |
| Complex celebration (confetti) | 600 – 1000ms | Reward should feel special |
| Loading / skeleton | ∞ loop | Ongoing until data loads |

> **Rule:** Animations faster than 100ms feel invisible; animations slower than 500ms feel sluggish. Stay in 200–400ms for most UI transitions.

### React Native Animated API

```typescript
import { Animated, Easing } from 'react-native';

// Fade In on mount
function FadeInView({ children }: { children: React.ReactNode }) {
  const opacity = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    Animated.timing(opacity, {
      toValue: 1,
      duration: 300,
      easing: Easing.out(Easing.ease),
      useNativeDriver: true,
    }).start();
  }, []);

  return <Animated.View style={{ opacity }}>{children}</Animated.View>;
}

// Spring bounce on press
function SpringButton({ onPress, children }: any) {
  const scale = useRef(new Animated.Value(1)).current;

  const handlePress = () => {
    Animated.sequence([
      Animated.timing(scale, { toValue: 0.95, duration: 100, useNativeDriver: true }),
      Animated.spring(scale, { toValue: 1, useNativeDriver: true }),
    ]).start();
    onPress?.();
  };

  return (
    <Animated.View style={{ transform: [{ scale }] }}>
      <TouchableOpacity onPress={handlePress}>{children}</TouchableOpacity>
    </Animated.View>
  );
}
```

---

## 5. Lottie Animations in React Native

**Lottie** renders After Effects animations as JSON, giving smooth vector animations at tiny file sizes.

### Installation

```bash
npm install lottie-react-native
# iOS
npx pod-install
```

### Basic Usage

```typescript
import LottieView from 'lottie-react-native';
import { useRef } from 'react';

export function SuccessAnimation() {
  const animationRef = useRef<LottieView>(null);

  return (
    <LottieView
      ref={animationRef}
      source={require('./assets/animations/success-checkmark.json')}
      autoPlay
      loop={false}
      speed={1.2}
      style={{ width: 120, height: 120 }}
      onAnimationFinish={() => console.log('Animation done!')}
    />
  );
}
```

### Controlled Playback (Gamification)

```typescript
export function XPCelebration({ visible }: { visible: boolean }) {
  const ref = useRef<LottieView>(null);

  useEffect(() => {
    if (visible) {
      ref.current?.reset();
      ref.current?.play();
    }
  }, [visible]);

  if (!visible) return null;

  return (
    <LottieView
      ref={ref}
      source={require('./assets/animations/confetti.json')}
      loop={false}
      style={StyleSheet.absoluteFillObject}
      pointerEvents="none"   // Don't block touch events
    />
  );
}
```

### Common Lottie Animation Sources

| Resource | Type | Notes |
|---|---|---|
| [LottieFiles.com](https://lottiefiles.com) | Free + Paid | Largest library; filter by category |
| Adobe After Effects | Custom | AE + Bodymovin plugin for export |
| [IconScout](https://iconscout.com) | Paid | High-quality micro-animations |
| [useAnimations.com](https://useanimations.com) | Paid | React/React Native ready |

### Lottie Best Practices

```
✓  Keep animation JSON files under 50 KB
✓  Use loop: false for celebration/feedback animations
✓  Use pointerEvents="none" for overlay animations
✓  Prefer useNativeDriver where supported
✓  Test on low-end devices — complex Lottie can be CPU-heavy
✗  Avoid large raster images inside Lottie JSON (inflates file size)
✗  Don't play multiple heavy Lottie animations simultaneously
```

---

## External References

1. [LottieFiles Documentation](https://docs.lottiefiles.com/) — Integration guides for React Native, Web, iOS, and Android
2. [Gamification by Design (O'Reilly)](https://www.oreilly.com/library/view/gamification-by-design/9781449341565/) — Core frameworks for motivation-driven design
3. [Web Animations API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API) — Native browser animation API, easing functions reference

---

*← [Back to README](../README.md) · Next: [IDE Environment](../06-collaboration-and-tools/01-ide-environment.md) →*
