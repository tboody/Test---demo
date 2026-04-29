# i.am.dani — System Architecture

## Table of Contents

- [Overview](#overview)
- [Repo Use Cases](#repo-use-cases)
- [High-Level Architecture](#high-level-architecture)
- [Core Components](#core-components)
- [Data Flow](#data-flow)
- [Code Implementation](#code-implementation)
- [Integration Points](#integration-points)
- [Configuration](#configuration)
- [Monitoring and Operations](#monitoring-and-operations)

---

## Overview

**i.am.dani** is a real-time, MIDI-controlled, audio-reactive visual installation system built on Java and the Processing graphics library. It was created to celebrate the 40th anniversary of the MSX home computer platform (1983) and draws thematic inspiration from DANI, a text-based chatbot from 1986.

At runtime, the system renders a fullscreen 3D OpenGL sketch that reacts continuously to live audio input. A performer or operator drives the visuals in real time using a hardware MIDI controller (or the keyboard as a fallback), selecting from a pool of more than 40 discrete visual pieces and adjusting colour, rotation, speed, and opacity parameters without interrupting the display.

**Key characteristics:**

- **Pluggable visual system.** All visual pieces implement a common `Art` abstract base class and are registered at startup into an indexed `ArrayList`. Switching between visuals is a single integer increment.
- **Layered audio analysis.** A 512-sample FFT (Hamming window) produces log-averaged frequency bands, smoothed beat detection (kick, snare, hat), and a running amplitude envelope—all of which individual visuals read freely via the shared `Visual` parent.
- **Quaternion-driven animation.** 3D orientation is encoded as quaternions and interpolated via configurable easing curves (nine curve types, three ease directions) so that rotation changes glide smoothly rather than jumping.
- **Retro MSX terminal aesthetic.** A simulated MSX BASIC console overlays the screen, printing status messages, parameter values, and randomly chosen philosophical or retro-computing quotes.
- **Collaborative contribution model.** Student contributors from TU Dublin each add their own `Art` subclass inside a personal package; the orchestrator loads all of them identically.

The codebase lives entirely under `java/src/`, compiled to `java/bin/`, with assets in `java/data/` and third-party JARs in `java/lib/`.

---

## Repo Use Cases

### 1. Live VJ performance — navigate between visuals in real time

**Trigger:** Operator presses arrow keys or MIDI notes 57/58 on the connected controller.  
**Code path:** `IAMDANI.keyPressed()` / `MoveMusicHandler.noteOn()` → `IAMDANI.change(int)` → `arts.get(previous).exit()`, `arts.get(next).enter()`.  
**Outcome:** The outgoing visual's `exit()` is called, the incoming visual's `enter()` is called (resetting any per-visual state), and `draw()` on the next frame calls `render()` on the new visual.  
**Constraints:** Visual index wraps modulo `arts.size()`; if a negative index is supplied, it wraps from the end of the list.

### 2. Cueing and launching a specific visual

**Trigger:** Operator uses MIDI CC 75 (mapped to a knob on the BeatStep) or keyboard key `h` (MIDI note 52) to pre-select and then launch a target visual.  
**Code path:** `MoveMusicHandler.controllerChange()` sets `v.cue`; MIDI note 42 or key `h` calls `IAMDANI.change(cue)`.  
**Outcome:** Allows a performer to pre-select the next visual (and see its name printed in the console) before switching, enabling prepared live transitions.

### 3. Audio-reactive rendering of the active visual

**Trigger:** Processing's internal render loop calls `IAMDANI.draw()` once per frame (target: monitor refresh rate).  
**Code path:** `draw()` → `calculateFFT()` → `calculateFrequencyBands()` → `calculateAverageAmplitude()` → `art.render(frameCount)`.  
**Outcome:** The active `Art` subclass reads `v.smoothedBands[]`, `v.smothedAmplitude`, `v.beat.isKick()`, `v.yaw`, `v.hue`, `v.alp`, and related fields to produce audio-reactive geometry on screen.

### 4. Adjusting visual parameters via MIDI or keyboard

**Trigger:** Operator turns a MIDI knob (CC message) or presses a mapped key.  
**Code path:** `IAMDANI.controllerChange()` delegates to `MoveMusicHandler.controllerChange()`, which maps the CC number and 0–127 value to a named target field (`targetHue`, `targetSpe`, `targetAld`, `targetBas`, `targetMul`, `targetAlp`, `targetPit`, `targetRol`, `targetCCo`, `targetCqz`).  
**Outcome:** Target values are applied directly or interpolated in the next `draw()` call. Changes are printed to the MSX console overlay in real time.

### 5. Animated rotation transition with easing

**Trigger:** Operator randomises rotation (MIDI note 46, key `f`) or adjusts the pitch/yaw/roll targets.  
**Code path:** `IAMDANI.startEase()` encodes the current and target Euler angles into `from` and `to` quaternions, resets `t = 0`, and during subsequent `draw()` calls, `Ease.Map2()` drives SLERP interpolation until `t >= duration`.  
**Outcome:** 3D orientation glides from the current pose to the new pose over `duration` seconds using the currently selected easing curve (default: `EXPONENTIAL / EASE_IN_OUT`).

### 6. Dynamic OBJ model loading at startup

**Trigger:** `IAMDANI.setup()` calls `loadModels()`.  
**Code path:** `loadModels()` scans `./java/data/` for `*.obj` files, registers each as a `Models1` art piece in group 6, and additionally registers `MSXLogos` and `IFCubes` variants when the filename encodes the relevant token.  
**Outcome:** Any OBJ file placed in `./java/data/` before launch is automatically available as a visual, without code changes.

### 7. Algorithmic poetry display (DANI visual)

**Trigger:** Operator selects one of the two `DANI` art pieces (`shakespere.txt` or `captainb.txt`).  
**Code path:** `DANI.enter()` calls `writeSonnet()` to assemble a Markov-like poem from the loaded word model; `DANI.render()` types the poem character-by-character to the screen.  
**Outcome:** A self-written piece of algorithmic poetry, derived from Captain Beefheart lyrics or Shakespeare, appears letter-by-letter as a fullscreen text animation.

---

## High-Level Architecture

```mermaid
graph TD
    A[Main.main] -->|PApplet.runSketch| B[IAMDANI extends Visual]

    subgraph Audio Layer
        C[Minim AudioInput] -->|raw PCM samples| D[FFT - Hamming 512]
        D -->|forward transform| E[calculateFrequencyBands]
        C -->|raw PCM samples| F[BeatDetect - kick/snare/hat]
        E -->|smoothedBands| G[Visual Parameters]
        F -->|beat flags| G
        C -->|amplitude| H[calculateAverageAmplitude]
        H -->|smothedAmplitude| G
    end

    subgraph Input Layer
        I[MIDI Hardware - BeatStep] -->|noteOn / CC| J[MidiBus]
        J -->|callbacks| B
        K[Keyboard] -->|keyPressed| B
        B -->|delegates| L[ControllerHandler - MoveMusicHandler / AKAIControllerHandler]
        L -->|mutates target fields| G
    end

    subgraph Visual Layer
        G -->|yaw pit rol hue alp ald spe bas mul| M[Art.render]
        M --- N[FlippedWaveform]
        M --- O[DANI - Poetry]
        M --- P[Life - Game of Life]
        M --- Q[Models1 - OBJ 3D]
        M --- R[FractalTree]
        M --- S[40+ other Art subclasses]
    end

    subgraph Animation Layer
        T[Ease.Map2 - easing curves] -->|SLERP t param| U[Quaternion SLERP]
        U -->|yaw pit rol| G
    end

    subgraph UI Layer
        V[ControlP5 Textarea] -->|console overlay| W[Screen]
        G --> W
    end

    B -->|draw loop| M
    B -->|timeDelta| T
```

**Architectural notes visible in the codebase:**

- `IAMDANI` is the sole concrete `PApplet` subclass. All state management, audio processing, input routing, and render dispatch flow through this single class (1,238 lines). This is characteristic of Processing's single-sketch model.
- `Art` subclasses hold no audio state of their own; they read everything from the `IAMDANI` instance held in their `v` field. This gives the orchestrator full control over all visual parameters.
- The two `Visual` layers (`ie.tudublin.Visual` and `ie.tudublin.visual.Visual`) represent an incremental refactoring. `ie.tudublin.Visual` is the active base used by `IAMDANI`; `ie.tudublin.visual.Visual` is a more formally documented extension that adds an `AudioAnalysis` wrapper but is not used as the primary inheritance path for `IAMDANI`.

---

## Core Components

### `ie.tudublin.Main`
**File:** `java/src/ie/tudublin/Main.java`  
The sole entry point. Creates an `IAMDANI` instance and passes it to `PApplet.runSketch()`, which hands control to the Processing runtime.

### `ie.tudublin.Visual` (abstract)
**File:** `java/src/ie/tudublin/Visual.java`  
Extends `processing.core.PApplet`. Owns all audio infrastructure: `Minim`, `AudioInput`, `AudioPlayer`, `FFT`, `BeatDetect`, and `AudioAnalysis`. Provides `startMinim()`, `startListening()`, `loadAudio()`, `calculateFFT()`, `calculateFrequencyBands()`, and `calculateAverageAmplitude()`. Also holds the shared visual state fields: `hue`, `pit`, `yaw`, `rol`, `cco`, `alp`, `spe`, `bas`, `mul`, `bands[]`, `smoothedBands[]`, `smothedAmplitude`.

### `ie.tudublin.IAMDANI`
**File:** `java/src/ie/tudublin/IAMDANI.java`  
The concrete orchestrator (extends `ie.tudublin.visual.Visual`, which itself extends `ie.tudublin.Visual`). Responsibilities:
- Declares and populates the `arts` ArrayList and `groups` HashMap during `setup()`.
- Runs the main `draw()` loop: background blending, easing, FFT, beat, amplitude, visual dispatch, console rendering, screenshot capture.
- Handles all keyboard and MIDI input, delegating hardware-specific CC decoding to a `ControllerHandler`.
- Owns the MSX BASIC console (`StringBuilder console`, `ControlP5 Textarea myTextarea`).
- Maintains all target/current pairs for smoothly animated parameters.

### `ie.tudublin.Art` (abstract)
**File:** `java/src/ie/tudublin/Art.java`  
Minimal abstract base for all visual pieces. Holds a reference to `IAMDANI v`. Declares `render()`, `render(int elapsed)`, `enter()`, and `exit()`. Every visual piece in the system is a concrete subclass.

### `ie.tudublin.Ease`
**File:** `java/src/ie/tudublin/Ease.java`  
Pure-static utility. Implements `Map2()`: a parameterised range mapper supporting nine easing curves (LINEAR, QUADRATIC, CUBIC, QUARTIC, QUINTIC, SINUSOIDAL, EXPONENTIAL, CIRCULAR, sqrt) and three directions (EASE_IN, EASE_OUT, EASE_IN_OUT). Also provides `map3()` for arbitrary power exponents.

### `ie.tudublin.ControllerHandler` (interface)
**File:** `java/src/ie/tudublin/ControllerHandler.java`  
Defines the two callbacks `noteOn()` and `controllerChange()` that decouple hardware-specific MIDI mapping from `IAMDANI`. Implementations are `MoveMusicHandler` (Arturia BeatStep), `AKAIControllerHandler` (AKAI LPD8 mk2), and `BEATSStepControllerhandler`.

### `ie.tudublin.visual.MoveMusicHandler`
**File:** `java/src/ie/tudublin/visual/MoveMusicHandler.java`  
The primary MIDI controller handler. Maps CC numbers (e.g., 7 → speed, 74 → hue, 77 → yaw, 75 → cue index, 76 → alpha decay) to `IAMDANI` target fields by linearly scaling the 0–127 controller value into the field's physical range. Maps note-on pitches (57/58/59 → previous/next/random visual, 44/36 → hue shift, etc.) to visual and parameter changes.

### `ie.tudublin.visual.AudioAnalysis`
**File:** `java/src/ie/tudublin/visual/AudioAnalysis.java`  
Implements `ddf.minim.AudioListener`. Receives raw PCM sample arrays from Minim on each audio buffer callback. Internally maintains three `Channel` instances (left, right, mix), each computing amplitude, waveform, log-averaged frequency bands, and spectrum with lerp smoothing. Beat detection is called once per callback on the left channel to avoid double-counting.

### `infiniteforms.*`
**Files:** `java/src/infiniteforms/`  
A collection of more complex 3D visual generators: `Models1` (OBJ loader), `City` (procedural city), `Terrain` (height-mapped terrain), `IFCubes` (recursive cube structure), `Life` (Conway's Game of Life on a grid), `Nematode` (worm simulation). All extend `Art`.

### `themidibus.*`
**Files:** `java/src/themidibus/`  
A bundled copy of the TheMidiBus library. `MidiBus` enumerates available MIDI input devices and routes incoming messages to registered `MidiListener` implementations. `Note` and `ControlChange` encapsulate individual MIDI events.

### Student contribution packages
**Files:** `java/src/c21348423/`, `java/src/C21381381/`, `java/src/C22396101/`, etc.  
Each contributor package contains one or more `Art` subclasses registered into `IAMDANI.setup()`. They follow the same pattern as system-provided visuals and have no special treatment at runtime.

---

## Data Flow

### Audio pipeline

Audio samples flow from the OS audio device through Minim into the Processing sketch once per audio buffer period (~11 ms at 44,100 Hz / 512 samples):

1. `Minim.getLineIn()` opens a mono `AudioInput` at 44,100 Hz, 16-bit, 512-sample frame.
2. The `AudioInput`'s left channel buffer (`ai.left`) is stored in `ab`.
3. `AudioAnalysis` (implementing `AudioListener`) receives each buffer as a callback; it updates per-channel amplitude, waveform, bands, and spectrum, and triggers `BeatDetect.detect()`.
4. On each `draw()` call, `calculateFFT()` calls `fft.forward(ab)` (Hamming window), then `calculateFrequencyBands()` computes nine log-averaged bands and lerp-smooths them into `smoothedBands[]`, and `calculateAverageAmplitude()` computes and lerp-smooths the scalar amplitude.

### Parameter flow

Inputs (MIDI CC, MIDI note-on, keyboard) write to `target*` fields. In each `draw()` call the `target*` values are either applied directly (`cco = targetCCo`) or, for 3D rotation, interpolated via the easing/quaternion system into the current live fields (`yaw`, `pit`, `rol`, `spe`). Art classes read the live fields.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant MIDI as MIDI Device
    participant MB as MidiBus
    participant IADANI as IAMDANI
    participant CH as ControllerHandler
    participant Art as Active Art

    Op->>MIDI: turns knob (CC 74 = hue)
    MIDI->>MB: CC message ch=0, num=74, val=80
    MB->>IADANI: controllerChange(0, 74, 80)
    IADANI->>CH: controllerChange(0, 74, 80)
    CH->>IADANI: targetHue = map(80, 0, 127, 0, 255) = ~160

    Note over IADANI: next draw() frame
    IADANI->>IADANI: hue = targetHue (160)
    IADANI->>Art: art.render(frameCount)
    Art->>Art: stroke(v.hueShift(...), 255, 255, v.alp)
```

### Rotation easing flow

```mermaid
sequenceDiagram
    participant Op as Operator
    participant IADANI as IAMDANI
    participant Ease as Ease.Map2
    participant Q as Quaternion SLERP

    Op->>IADANI: noteOn pitch=46 (randomise rotation)
    IADANI->>IADANI: targetYaw/Pit/Rol = random values
    IADANI->>IADANI: startEase() — encode from/to quaternions, t=0
    loop each draw() while t < duration
        IADANI->>Ease: Map2(t, 0, duration, 0, 1, EXPONENTIAL, EASE_IN_OUT)
        Ease-->>IADANI: qt (0..1)
        IADANI->>Q: q.setSlerp(from, to, qt)
        Q-->>IADANI: interpolated quaternion
        IADANI->>IADANI: q.toEuler() → yaw, pit, rol
        IADANI->>IADANI: t += timeDelta
    end
```

---

## Code Implementation

### Entry point

**File: `java/src/ie/tudublin/Main.java`**
```java
public class Main {
    public void startUI() {
        String[] a = {"MAIN"};
        processing.core.PApplet.runSketch(a, new IAMDANI());
    }

    public static void main(String[] args) {
        Main main = new Main();
        main.startUI();
    }
}
```

Explanation: `main()` is the JVM entry point. `PApplet.runSketch()` hands the `IAMDANI` instance to Processing's internal windowing and render loop, which then calls `settings()`, `setup()`, and `draw()` in sequence.

---

### Screen and audio initialisation (`settings` and `setup`)

**File: `java/src/ie/tudublin/IAMDANI.java`**
```java
public void settings() {
    fullScreen(P3D, 3);
}

public void setup() {
    loadFonts();
    defaults();
    // ... colour and parameter defaults ...
    colorMode(HSB);
    startMinim();               // initialises Minim, FFT, BeatDetect
    cp5 = new ControlP5(this);  // UI overlay library
    resetMessage();             // prints MSX BASIC boot sequence to console
    midiConnect();              // scans for BeatStep / AKAI device
    startListening();           // opens AudioInput at 44100 Hz mono

    loadModels();               // registers OBJ files as Art instances
    addArt(0, new FlippedWaveform(this));
    addArt(0, new DANI(this, "captainb.txt"));
    // ... 40+ more addArt() calls ...

    art = new Splash(this);
    art.enter();
}
```

Explanation: `settings()` must call `fullScreen()` or `size()` before any drawing occurs (Processing requirement). `setup()` runs once; the order matters — Minim must start before `startListening()`, and arts must be added before the first `draw()` call selects one.

---

### Audio foundation — FFT, frequency bands, and beat detection

**File: `java/src/ie/tudublin/Visual.java`**
```java
public void startMinim() {
    minim = new Minim(this);
    fft = new FFT(frameSize, sampleRate);   // 512 samples, 44100 Hz
    bands = new float[(int) log2(frameSize)];
    smoothedBands = new float[bands.length];
    fft.logAverages(60, 3);

    beat = new BeatDetect(frameSize, sampleRate) {
        @Override public boolean isKick() {
            int upper = 6 >= super.detectSize() ? super.detectSize() : 6;
            return isRange(1, upper, 2);
        }
        @Override public boolean isSnare() {
            int lower = 8 >= super.detectSize() ? super.detectSize() : 8;
            int upper = super.detectSize() - 1;
            int thresh = (upper - lower) / 3 + 1;
            return isRange(lower, upper, thresh);
        }
        @Override public boolean isHat() {
            int lower = super.detectSize() - 7 < 0 ? 0 : super.detectSize() - 7;
            int upper = super.detectSize() - 1;
            return isRange(lower, upper, 1);
        }
    };
    beat.setSensitivity(50);
    this.aAnalysis = new AudioAnalysis(fft, beat, 0.5f);
}
```

Explanation: `BeatDetect` is subclassed anonymously to override the default frequency ranges for kick (bins 1–6), snare (bins 8–top), and hat (top 7 bins). Custom thresholds make the detection better suited to live electronic music. The `AudioAnalysis` wrapper holds a lerp factor of 0.5 for its own smoothing pass.

---

### Frequency band calculation

**File: `java/src/ie/tudublin/Visual.java`**
```java
protected void calculateFrequencyBands() {
    for (int i = 0; i < bands.length; i++) {
        int start = (int) pow(2, i) - 1;
        int w     = (int) pow(2, i);
        int end   = start + w;
        float average = 0;
        for (int j = start; j < end; j++) {
            average += fft.getBand(j) * (j + 1);
        }
        average /= (float) w;
        bands[i] = average * 5.0f;
        smoothedBands[i] = lerp(smoothedBands[i], bands[i], 0.05f);
    }
}
```

Explanation: Each band `i` covers a power-of-two window of FFT bins, weighted by bin index (boosting higher harmonics). The result is scaled by 5.0 and then lerp-smoothed at 0.05 per frame to remove jitter. `smoothedBands[]` is what most `Art` subclasses read.

---

### Main draw loop

**File: `java/src/ie/tudublin/IAMDANI.java`**
```java
public void draw() {
    try {
        // 1. Trail effect — subtract background slightly each frame
        colorMode(RGB);
        blendMode(SUBTRACT);
        fill(255, ald);
        pushMatrix(); translate(0, 0, -5000);
        rect(-width * 5, -height * 5, width * 10, height * 10);
        popMatrix();
        blendMode(BLEND);
        colorMode(HSB, 255, 255, 255);

        // 2. Rotation easing — quaternion SLERP
        if (t <= duration) {
            t += timeDelta;
            t = min(duration, t);
            Quaternion q = new Quaternion();
            float qt = Ease.Map2(t, 0, duration, 0f, 1.0f, ease, type);
            q.setSlerp(from, to, qt);
            q.normalize();
            float[] euler = new float[3];
            q.toEuler(euler);
            yaw = euler[0]; pit = euler[1]; rol = euler[2];
            spe = Ease.Map2(t, 0, duration, startSpe, targetSpe, ease, type);
        } else {
            yaw = lerp(yaw, targetYaw, 0.1f);
            pit = lerp(pit, targetPit, 0.1f);
            rol = lerp(rol, targetRol, 0.1f);
        }

        // 3. Apply non-rotational targets directly
        cco = targetCCo; spe = targetSpe; alp = targetAlp;
        bas = targetBas; mul = targetMul; hue = targetHue;
        ald = targetAld;

        // 4. Audio analysis
        calculateFFT();
        calculateFrequencyBands();
        calculateAverageAmplitude();

        // 5. Render active visual
        pushMatrix(); pushStyle();
        art.render(frameCount);
        popStyle(); popMatrix();

        // 6. Housekeeping — random console messages, screenshots, stats
        if (millis() > toPass) {
            println(randomMessages[(int) random(0, randomMessages.length)]);
            toPass = millis() + (int) random(10000);
        }
        if (takeScreenshot) { takeScreenshot(); takeScreenshot = false; }
        if (showConsole)    { showStats(); }

    } catch (Exception e) {
        e.printStackTrace();
        defaults();
    }

    // Frame-rate-independent time delta
    int now = millis();
    timeDelta = (now - last) / 1000.0f;
    last = now;
    offs += timeDelta * 10.0f;
    targetCCo += timeDelta * 10.0f;
}
```

Explanation: The draw loop is the heartbeat of the entire system. Every concern — background fade, animation easing, audio analysis, visual rendering, and console updates — is serialised within a single try-catch block. Exceptions reset parameters to defaults and continue rather than crashing the sketch. `timeDelta` makes animation frame-rate independent.

---

### Visual registration and grouping

**File: `java/src/ie/tudublin/IAMDANI.java`**
```java
void addArt(int g, Art p) {
    ArrayList<Integer> group = null;
    if (groups.containsKey(g)) {
        group = groups.get(g);
    } else {
        group = new ArrayList<Integer>();
        groups.put(g, group);
    }
    group.add(arts.size());
    arts.add(p);
}
```

Explanation: `addArt()` appends the new `Art` to the flat `arts` list (its index is `arts.size() - 1` after the add) and records that index in the appropriate group bucket. Groups (0–7) are used by `changeToGroupVisual()` to cycle within a thematic category. The flat list is used for sequential or random navigation.

---

### Visual switching

**File: `java/src/ie/tudublin/IAMDANI.java`**
```java
public void change(int into) {
    if (into < 0) {
        into = arts.size() + into;
    }
    into = into % arts.size();
    if (whichVisual >= 0 && whichVisual < arts.size()) {
        arts.get(whichVisual).exit();
        println("OK");
    }
    whichVisual = into;
    alp = 0;
    art = arts.get(whichVisual);
    art.enter();
    println("bload \"" + art.getClass().getSimpleName().toLowerCase() + ".art\""
        + " " + art.toString());
    println("ok");
    println("run");
}
```

Explanation: Index normalisation handles both negative wrap-around and modulo overflow. Setting `alp = 0` at the moment of switch produces a brief fade-in on the next visual (since `alp` lerps toward `targetAlp` in subsequent frames — or in the current codebase is set directly to `targetAlp`). The console prints a simulated BASIC `bload` statement naming the incoming art class.

---

### MIDI input routing

**File: `java/src/ie/tudublin/IAMDANI.java`**
```java
public void noteOn(int channel, int pitch, int velocity) {
    if (ch != null)
        ch.noteOn(channel, pitch, velocity);
}

public void controllerChange(int channel, int number, int value) {
    ch.controllerChange(channel, number, value);
}
```

**File: `java/src/ie/tudublin/visual/MoveMusicHandler.java`**
```java
if (number == 74) {
    v.targetHue = v.map((float) value, 0.0f, 127.0f, 0.0f, 255.0f);
    if (v.exp) v.println("EUH " + v.nf(v.targetHue, 3, 2));
}
if (number == 77) {
    v.targetYaw = v.map((float) value, 0.0f, 127.0f, -v.PI, v.PI);
    if (v.exp) v.println("WAY " + v.nf(v.degrees(v.targetYaw), 4, 0));
}
if (number == 90) {
    v.duration = v.map((float) value, 0.0f, 127.0f, 0.0f, 10.0f);
    if (v.exp) v.println("DUR " + v.nf(v.duration, 3, 2));
}
```

Explanation: `IAMDANI` implements `MidiListener` but immediately delegates to the active `ControllerHandler`. This allows swapping the entire control mapping at runtime (`midiConnect()` can assign a different handler). `v.exp` is a debug flag that gates all console logging of MIDI values.

---

### Easing curves

**File: `java/src/ie/tudublin/Ease.java`**
```java
case EXPONENTIAL:
    if (type == TYPE.EASE_IN_OUT) {
        t /= d / 2;
        if (t < 1) return c / 2 * PApplet.pow(2, 10 * (t - 1)) + b;
        t--;
        return c / 2 * (-PApplet.pow(2, -10 * t) + 2) + b;
    }
    break;
```

Explanation: `Ease.Map2()` normalises the input value into the standard `[0,1]` time domain before applying the curve formula, then maps the result into the output range `[start2, stop2]`. The default `EXPONENTIAL / EASE_IN_OUT` case creates a slow start, fast middle, and slow finish — well-suited to dramatic camera-angle changes during a live performance.

---

### A concrete Art subclass — `FlippedWaveform`

**File: `java/src/ie/tudublin/FlippedWaveform.java`**
```java
public void render(int ellapsed) {
    v.rotateX(v.pit);
    v.rotateY(v.yaw);
    v.rotateZ(v.rol);

    float bs = v.ab.size() / 10;
    for (int i = 0; i < bs; i++) {
        v.stroke(v.hueShift(v.map(i, 0, bs, 0, 255)), 255, 255, v.alp);
        float sample = v.smoothedBuffer[i * 4] * v.width * v.getSmoothedAmplitude() * 10.0f;
        float x = v.map(i, 0, bs, v.halfWidth - v.halfDrawable, v.halfWidth + v.halfDrawable);
        v.line(x, v.height / 2 - sample, x, v.height / 2 + sample);
        v.circle(x, v.height / 2 + sample + 3, 6);
        v.circle(x, v.height / 2 - (sample + 3), 6);
    }
}
```

Explanation: This is the simplest possible Art implementation. It applies the shared rotation parameters (`pit`, `yaw`, `rol`), then iterates over a decimated slice of the audio buffer, drawing a vertical line and endpoint circles at each position. Line height scales with `smothedAmplitude`, so the waveform visibly grows and shrinks with the music. Colour cycles across the hue spectrum using `hueShift()`.

---

### MSX console and parameter display

**File: `java/src/ie/tudublin/IAMDANI.java`**
```java
public static void println(String o) {
    instance.console.append(o + "\n");
    int len = instance.console.length();
    if (len > 5000) {
        instance.console = new StringBuilder(
            instance.console.subSequence(len - 1000, len));
        println("Trunc");
    }
    if (instance.myTextarea != null) {
        instance.myTextarea.setText(shiftString(instance.console.toString(), sst));
        instance.myTextarea.scroll(1.0f);
    }
    System.out.println(o);
}
```

Explanation: `println()` is a static method that appends to the shared `StringBuilder` console buffer, caps it at 5,000 characters by trimming to the most recent 1,000, applies an optional Caesar-cipher shift (when `sst != 0`) to the displayed text, and updates the ControlP5 textarea in real time. Every parameter change, visual switch, and audio event routes through this method.

---

## Integration Points

### Processing (core.jar)
The entire rendering pipeline depends on Processing's `PApplet`. `IAMDANI` extends `PApplet` (via the `Visual` chain). All drawing primitives (`line`, `circle`, `rect`, `rotateX`, `text`, `fill`, `stroke`, `pushMatrix`, `popMatrix`, `blendMode`), the main loop (`settings`, `setup`, `draw`), font loading, image saving, and colour math are Processing APIs. `core.jar` is bundled in `java/lib/`.

### Minim (minim.jar)
Used for all audio I/O and analysis. `Minim.getLineIn()` opens the system audio device; `FFT` performs frequency analysis; `BeatDetect` classifies transients. `AudioListener` callbacks are the mechanism by which the `AudioAnalysis` class receives real-time sample data. All Minim JARs (`minim.jar`, `jsminim.jar`, `jl1.0.1.jar`, `mp3spi1.9.5.jar`, `tritonus_*.jar`) are bundled.

### JOGL / gluegen (jogl-all.jar, gluegen-rt.jar)
Provides the OpenGL bindings used by Processing's P3D renderer. Quaternion maths (`com.jogamp.opengl.math.Quaternion`) is used directly in `IAMDANI` for rotation interpolation. Platform-native JARs for Windows, macOS, and Linux are all present in `java/lib/`.

### TheMidiBus (bundled source in `java/src/themidibus/`)
A Processing MIDI library included as source rather than a pre-compiled JAR. Wraps `javax.sound.midi` to enumerate input devices and route MIDI messages. `IAMDANI` implements the `MidiListener` interface from this package.

### ControlP5 (ControlP5.jar)
Provides the `Textarea` widget used to render the MSX console overlay. Configured with a custom pixel font, HSB colour derived from `cco`, and a target size that animates open or closed as `showConsole` toggles.

### SQLite JDBC (sqlite-jdbc-3.23.1.jar)
Present in `java/lib/` but no usage is evident in the current source files. Not documented further — its presence in the classpath may be a legacy dependency.

### RiTA (rita.jar) and Eliza (Eliza.jar)
Present in `java/lib/`. `Eliza.jar` is referenced thematically in the project description; no direct import of either library is evident in the inspected source files. Their use, if any, is inferred to be within the `DANI` visual or student packages not fully examined.

### JavaFX (javafx.*.jar)
Present in `java/lib/` alongside corresponding native DLLs. Used as a dependency of the JOGL/gstreamer pipeline on Windows for video or media playback. No direct JavaFX API calls are evident in the source.

---

## Configuration

### Hard-coded constants in `IAMDANI`

All system configuration is expressed as Java fields initialised inline or in `setup()`/`defaults()`. There are no external configuration files (no `.properties`, `.yaml`, or `.json` config).

| Field | Default value | Effect |
|---|---|---|
| `frameSize` | `512` | FFT window size and audio buffer size |
| `sampleRate` | `44100` | Audio sample rate in Hz |
| `ease` | `EXPONENTIAL` | Easing curve type for rotation animation |
| `type` | `EASE_IN_OUT` | Easing direction |
| `duration` | `1.0f` | Transition duration in seconds (adjustable at runtime via MIDI CC 90) |
| `bgColor` | `color(21, 29, 252)` | Background colour in RGB |
| `lineHeight` | `50` | Console textarea line height in pixels |
| `cg` | `18` | Hue step per shift action |
| `beat.setSensitivity` | `50` (Minim); `10` (BeatDetect in setup) | Beat detection sensitivity |

### Runtime-adjustable parameters (operator-facing)

These are the `target*` fields set by MIDI or keyboard input and applied in `draw()`:

| Parameter | Target field | MIDI CC (BeatStep) | Range |
|---|---|---|---|
| Hue | `targetHue` | CC 74 | 0–255 |
| Colour complement offset | `targetCCo` | CC 91 | 0–255 |
| Saturation | `targetSat` | — | 1–255 |
| Alpha (opacity) | `targetAlp` | CC 19 | 0–255 |
| Alpha decay (trail length) | `targetAld` | CC 76 | 0–50 |
| Speed multiplier | `targetSpe` | CC 7 | 0–3.58 |
| Bass boost | `targetBas` | CC 10 | 0–20 |
| Amplitude multiplier | `targetMul` | CC 114 | 0–2 |
| Yaw | `targetYaw` | CC 77 | −π to π |
| Pitch | `targetPit` | CC 17 | −π to π |
| Roll | `targetRol` | CC 93 | −π to π |
| Transition duration | `duration` | CC 90 | 0–10 s |
| Hue quantise | `targetCqz` | CC 71 | 1–255 |
| Console opacity | `con` | CC 18 | 0–255 |
| Font size | `bri` | CC 79 | 1–100 |
| Font index | `bhu` | CC 73 | 0–(n fonts − 1) |

### Asset paths

Asset paths are hard-coded relative to the working directory assumed to be the repository root:

- **Fonts:** `./java/data/*.ttf`
- **3D models:** `./java/data/*.obj`
- **Text files:** loaded by name (e.g., `"captainb.txt"`, `"shakespere.txt"`) via Processing's `sketchPath()` mechanism, resolving relative to `./java/data/`.
- **Screenshots:** saved to `../screenshots/i.am.dani-######.png`.

### MIDI device detection

`midiConnect()` iterates `MidiBus.availableInputs()` and matches on `curr.contains("BeatStep")`. The AKAI LPD8 pattern is commented out. If no device matches, the system continues with `ch = null`; all keyboard mappings still function because `keyPressed()` calls `ch.noteOn()` only for MIDI-mapped keys, but a null `ch` would cause a `NullPointerException` on those paths — this is a known fragility in the codebase.

### Debug/trace flag

`IAMDANI.exp` (default `true`) gates MIDI event logging to the console. Toggled at runtime by key `s` or `c`.

---

## Monitoring and Operations

### In-process console overlay

The primary operational feedback mechanism is the MSX BASIC-style console, rendered by the ControlP5 `Textarea`. Every parameter change, visual switch, MIDI event (when `exp = true`), and audio anomaly is written via `IAMDANI.println()`. The operator reads this overlay live on screen.

**Toggling:** MIDI note 51 / key `g` shows or hides the console. When hidden, `consoleSize` is set to 0 and the textarea is made invisible.

### Statistics HUD (`showStats`)

When the console is visible, `showStats()` is also called each frame. It renders a two-column readout in the lower-right corner of the screen (via `text()`) showing all key runtime parameters:

| Label | Value |
|---|---|
| `Z80` | Current speed (`spe`) |
| `IDX` | Current visual index |
| `AMP` | Smoothed amplitude |
| `ALD` | Alpha decay |
| `ALP` | Alpha |
| `YAW/PIT/ROL` | Current Euler angles in degrees |
| `TGY/TGP/TGR` | Target Euler angles |
| `HUE/BAS/MUL/BRI` | Colour and amplitude parameters |

Negative values cause the label to flash between two complementary hues (alternating every 60 frames) as a visual alert.

### System.out logging

`IAMDANI.println()` also writes every message to `System.out`, making all runtime events available in the terminal from which the sketch was launched. This is the closest equivalent to structured logging in the system.

### Screenshot capture

`takeScreenshot()` calls Processing's `saveFrame("../screenshots/i.am.dani-######.png")`, where `######` is replaced by the current frame count. Triggered by MIDI note 43 or key `p`. The flag `takeScreenshot` is set to true and checked within `draw()`, ensuring capture happens on a complete rendered frame.

### Error handling

The entire body of `draw()` is wrapped in a `try-catch (Exception e)`. On any unhandled exception, the stack trace is printed to `System.out` and `defaults()` is called to reset all parameters. This prevents a rendering error in any single `Art.render()` from terminating the sketch — a critical property for a live performance system.

### Random console messages

Every 10–~20 seconds (randomised), `draw()` prints one of approximately 50 hardcoded strings from `randomMessages[]`. These range from simulated BASIC errors ("Division by zero", "Out of memory") to philosophical quotes. This is aesthetic rather than operational, but its timing is based on `millis()` and contributes to the live console output an operator can observe.

### Failure modes

- **MIDI device absent at startup:** Caught in `midiConnect()` catch block; the system resets some visual defaults and continues without MIDI. A subsequent `ENTER` keypress retries the connection.
- **FFT called before audio input opens:** `calculateFFT()` throws `VisualException` if `ab == null`. Caught in `draw()` and printed to `System.out`.
- **OBJ file missing from `./java/data/`:** Processing's `loadShape()` will throw at `Models1` construction time. This would propagate to `setup()` and terminate the sketch — no defensive handling is present for asset loading.
- **No formal health checks, metrics exporters, or tracing instrumentation** are present in the repository. Monitoring is limited to the in-process console and `System.out`.
