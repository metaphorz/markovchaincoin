# Markov Chain Scrollytelling Example

## Goal
Create a simple scrollytelling demo with a two-state Markov chain (HEADS/TAILS) that animates based on scroll position.

---

## Design

### Visual Layout
```
+------------------------------------------+
|                                          |
|     +--------+         +--------+        |
|     |        |  0.5    |        |        |
|     | HEADS  |-------->| TAILS  |        |
|     |   O    |<--------|   O    |        |
|     +--------+   0.5   +--------+        |
|         ^                   ^            |
|         |                   |            |
|        0.5                 0.5           |
|     (self-loop)        (self-loop)       |
|                                          |
+------------------------------------------+
```

### Scroll Interaction
- **Sticky visualization** - Markov chain diagram stays fixed in center
- **Text cards scroll over** - Semi-transparent boxes describing each state/transition
- **Circle fill animation** - Gradual fill indicates current active state (0-100%)

### Story Sections
1. **Introduction** - Both circles empty, explain what a Markov chain is
2. **HEADS state** - HEADS circle fills, explain the state
3. **Transition** - Arrow highlights, explain probability
4. **TAILS state** - TAILS circle fills, HEADS empties
5. **Back to HEADS** - Demonstrates the stochastic flip

---

## Technical Approach

### Library: GSAP ScrollTrigger
Using GSAP ScrollTrigger for scroll-based animations because:
- "Scrub" feature gives continuous 0→1 progress tied to scroll position
- Maps perfectly to gradual fill animation
- Smooth interpolation built-in

### Single HTML File
Keep it simple - one `markov.html` with embedded CSS and JavaScript.

### Key Components
1. **SVG Markov chain** - Two circles with labels, bidirectional arrows, self-loops, probability labels
2. **CSS sticky positioning** - Keeps visualization fixed while text scrolls
3. **GSAP ScrollTrigger** - Scrub-based progress for each section
4. **SVG fill animation** - Use clip-path or mask animated by GSAP progress

### Fill Animation Technique
```
Empty state:     Filled state:
  +----+           +----+
  |    |           |████|
  | O  |    →      |█O██|
  |    |           |████|
  +----+           +----+
```
Use a secondary circle with clip-path animated by scroll progress.

---

## Todo

- [x] Create HTML structure with sticky SVG container and scrolling text sections
- [x] Build SVG Markov chain (two circles, arrows, self-loops, labels)
- [x] Add 5 text card sections with semi-transparent backgrounds
- [x] Implement GSAP ScrollTrigger for each section with scrub
- [x] Add circle fill animation using GSAP + clip-path
- [x] Style and test

---

## File Structure
```
/Users/paul/story/
├── markov.html                  # New scrollytelling demo
├── index.html                   # Previous template (keep)
├── projectplan.md               # This plan
└── scrollytelling-techniques.md # Reference notes
```

---

## Review

### What Was Built
A scrollytelling demo (`markov.html`) showing a two-state Markov chain that simulates coin flips.

### Key Features
- **Sticky SVG visualization** - Markov chain diagram stays centered while text scrolls
- **GSAP ScrollTrigger with scrub** - Smooth, continuous animations tied to scroll position
- **Gradual circle fill** - States fill/empty based on scroll progress using SVG clip-path
- **Arrow highlighting** - Transition arrows highlight during state changes
- **5 narrative sections** - Introduction, HEADS, Transition, TAILS, Back to HEADS

### Live Demo
https://metaphorz.github.io/markovchaincoin/markov.html

### Repository
https://github.com/metaphorz/markovchaincoin
