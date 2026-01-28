# Scrollytelling Techniques from Nature Magazine

Reference: https://www.nature.com/immersive/d41586-026-00088-9/index.html

Built with **Shorthand** - a visual storytelling platform.

---

## 1. Two Types of Text Presentation

### Narrative Text Blocks
- Flow normally like a traditional web article
- Used for introductions, transitions between sections
- Standard scrolling behavior

### Text Cards/Boxes
- Semi-transparent dark background overlays
- Scroll over sticky visualizations
- Provide context for what's currently highlighted in the graphic
- Appear and disappear as user scrolls through sections

---

## 2. Sticky Visualizations with Scroll-Triggered States

The key technique: a visualization stays **fixed in position** while text cards scroll past it. The visualization **transforms based on scroll position**.

### Example: Treemap of Cancelled Grants
The same treemap transitions through multiple states:

| Scroll Position | Visualization State |
|-----------------|---------------------|
| Initial | Grayscale with exploding particles |
| State 1 | Orange highlight (New York grants) |
| State 2 | Orange + Brown (multiple states) |
| State 3 | Scattered orange (large grants - clinical trials) |
| State 4 | Orange/Blue (NIH vs NSF grants) |
| State 5 | Gray/Orange (infectious disease grants) |
| State 6 | Blue highlight (reinstated grants) |

---

## 3. Animation Effects

### Particle Systems
- Small rectangles flying off the treemap
- Represents grants being "cancelled" or "lost"
- Creates emotional impact and visual metaphor

### 3D Animated Intro
- Floating glass/crystal shards
- Video or WebGL background
- Sets dramatic tone

### Smooth Transitions
- Color changes between states
- Opacity fades for text cards
- CSS transitions for polish

---

## 4. Multiple Visualization Types

The article uses different chart types for different data stories:

1. **Treemap** - Shows grants by size, grouped by state/category
2. **Bar Charts** - Shows grants over time (NSF, NIH)
3. **Multi-line Charts** - Shows staff changes across multiple agencies

Each visualization type is chosen to best represent that particular data story.

---

## 5. Technical Implementation Patterns

### CSS
```css
/* Sticky container for visualization */
.visualization-container {
  position: sticky;
  top: 0;
  height: 100vh;
}

/* Text cards that scroll over */
.text-card {
  position: relative;
  background: rgba(0, 0, 0, 0.7);
  margin: 50vh 0;
  padding: 2rem;
  max-width: 600px;
}
```

### JavaScript
```javascript
// Intersection Observer to detect which section is visible
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const state = entry.target.dataset.state;
      updateVisualization(state);
    }
  });
}, { threshold: 0.5 });

// Observe each text card
document.querySelectorAll('.text-card').forEach(card => {
  observer.observe(card);
});
```

### Scroll-Based Animation
```javascript
// For continuous scroll-driven animation
window.addEventListener('scroll', () => {
  const scrollProgress = window.scrollY / maxScroll;
  animateParticles(scrollProgress);
});
```

---

## 6. Content Structure

```
[Hero Section - Animated Background + Title]
    |
    v
[Narrative Introduction - Normal Scrolling Text]
    |
    v
[Scrollytelling Section 1]
  - Sticky Visualization (Treemap)
  - Text Card 1 → State 1
  - Text Card 2 → State 2
  - Text Card 3 → State 3
  - ...
    |
    v
[Transition Text]
    |
    v
[Scrollytelling Section 2]
  - Sticky Visualization (Bar Chart)
  - Text Cards...
    |
    v
[Continue pattern...]
```

---

## 7. Key Takeaways

1. **Same data, multiple stories** - The treemap shows the same underlying data but highlights different aspects based on scroll position

2. **Text drives the narrative** - Text cards tell the story; visualizations provide evidence

3. **Smooth transitions matter** - CSS transitions and animations create polish

4. **Viewport-filling graphics** - Visualizations fill the screen for impact

5. **Progressive disclosure** - Information is revealed gradually as user scrolls

6. **Emotional design** - Particle animations of grants "exploding away" creates emotional resonance

---

## Tools for Creating Scrollytelling

- **Shorthand** - Used by Nature (commercial)
- **Scrollama.js** - Lightweight scroll library
- **GSAP ScrollTrigger** - Professional animation library
- **D3.js** - For custom data visualizations
- **Three.js** - For 3D effects like the intro

---

*Notes compiled from analysis of Nature article, January 2026*
