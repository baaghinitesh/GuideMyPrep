# 13 — Guide My Prep SOUND NOTIFICATIONS & AUDIO SYNTHESIS SPECIFICATION

---

## 1. Zero-Dependency Web Audio Architecture

The **Guide My Prep Sound Notification System** generates crisp, musical feedback directly inside the browser using the native **Web Audio API**. It requires **zero external MP3/WAV audio assets**, eliminating network latency and bundle bloat.

```mermaid
graph LR
    Trigger[Notification Event] --> UnlockCheck{AudioContext State?}
    UnlockCheck -->|Suspended| Resume[Resume on User Gesture]
    UnlockCheck -->|Running| Synth[Synthesize Harmonic Waves]
    Resume --> Synth
    Synth --> Osc1[Oscillator 1: 659.25 Hz]
    Synth --> Osc2[Oscillator 2: 987.77 Hz]
    Osc1 & Osc2 --> Gain[Gain Node: Exponential Decay]
    Gain --> Dest[Audio Destination / Speakers]
    Synth --> VisualToast[Render Screen Toast Notification]
```

---

## 2. Harmonic Frequencies & Synthesis Engine (`next-client/lib/audio.ts`)

The signature Guide My Prep audio chime uses a harmonic pure fifth interval:

- **Primary Note ($E_5$):** $659.25\text{ Hz}$ (Pure Sine Wave)
- **Harmonic Note ($B_5$):** $987.77\text{ Hz}$ (Offset by $+60\text{ms}$)
- **Gain Envelope:** Starts at $0.15$ gain, decaying exponentially to $0.0001$ over $350\text{ms}$.

```typescript
export function playNotificationSound(): void {
  try {
    const AudioContextClass = window.AudioContext || (window as unknown as { webkitAudioContext: typeof AudioContext }).webkitAudioContext;
    if (!AudioContextClass) return;

    const ctx = new AudioContextClass();
    const now = ctx.currentTime;

    // Tone 1: E5 (659.25 Hz)
    const osc1 = ctx.createOscillator();
    const gain1 = ctx.createGain();
    osc1.type = 'sine';
    osc1.frequency.setValueAtTime(659.25, now);
    gain1.gain.setValueAtTime(0.12, now);
    gain1.gain.exponentialRampToValueAtTime(0.0001, now + 0.35);
    osc1.connect(gain1);
    gain1.connect(ctx.destination);
    osc1.start(now);
    osc1.stop(now + 0.35);

    // Tone 2: B5 (987.77 Hz)
    const osc2 = ctx.createOscillator();
    const gain2 = ctx.createGain();
    osc2.type = 'sine';
    osc2.frequency.setValueAtTime(987.77, now + 0.06);
    gain2.gain.setValueAtTime(0.10, now + 0.06);
    gain2.gain.exponentialRampToValueAtTime(0.0001, now + 0.42);
    osc2.connect(gain2);
    gain2.connect(ctx.destination);
    osc2.start(now + 0.06);
    osc2.stop(now + 0.42);
  } catch {
    // Graceful silent fallback if Web Audio is blocked
  }
}
```

---

## 3. Chrome / iOS / Safari Audio Context Autoplay Compliance

Modern desktop and mobile browsers (Chrome 71+, iOS Safari) enforce strict Web Audio autoplay policies:

1. **Qualified User Gestures Only (`next-client/lib/soundNotification.ts`)**:
   - `AudioContext` instantiation is strictly deferred until a genuine, qualified user gesture occurs.
   - Non-qualifying events like `pointerdown` are avoided. Global unlock listeners are bound exclusively to `click`, `keydown`, and `touchend` with `{ capture: true, passive: true }`.
2. **On-Demand Context Creation**:
   - Preemptive context instantiation during page load is prohibited. `initContext()` checks `navigator.userActivation?.hasBeenActive` and instantiates the `AudioContext` only when an actual playback request (`playChime()`, `playSuccess()`, `playPop()`) is triggered.
3. **Silent Error Suppression**:
   - `ctx.resume()` invocations are safely guarded with `.catch(() => {})` handlers, preventing unhandled promise rejections or console spam.

---

## 4. Visual Toast Pairing

Sound alerts are never played in isolation; they are paired with non-intrusive floating toasts (`next-client/components/ui/NotificationToast.tsx`):
- **Success Chime:** Lead converted, payment recorded, roll-call locked.
- **Warning Beep:** Timetable room collision detected, invalid score entry.
- **Notification Chime:** New inquiry arrived in CRM, doubt answered by faculty.

