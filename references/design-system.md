# Design System

> **Source of truth:** `assets/course-theme.css`. It loads last and sets the look. `assets/styles.css` holds the layout of the interactive parts.

One light look for every course, so they read as a family. What changes is the drawing and the title font, never the colours.

## Colours

| Name | Value | Job |
|---|---|---|
| Paper | `#fbfaf6` | Opening band |
| Sheet | `#fffdf8` | Page background |
| Tint | `#f5f0e2` | Callouts, cards, quiz options |
| Ink | `#1d1b19` | Text and strong lines |
| Soft ink | `#57534c` | Secondary text |
| Ink blue | `#2b478f` | Anything you can press, and finished days |
| Coral | `#e2694e` | One small accent, such as the current tab |

Light only. No dark mode, gradients, purple, or a colour per course.

## Type

Titles follow the subject. Set `data-title` on `<html>`:

- `plain`: Familjen Grotesk 600. Data, technical and work topics. The default.
- `reading`: Newsreader 500. Money, policy, history, ideas.
- `hand`: Excalifont 400. Playful or personal topics, only when the user asks.

Body text is Nunito Sans. JetBrains Mono is for code only. Smallest text is 14px.

```css
/* Sizes */
--text-xs: 0.75rem;   /* 12px */
--text-sm: 0.875rem;  /* 14px */
--text-base: 1rem;    /* 16px */
--text-lg: 1.125rem;  /* 18px */
--text-xl: 1.25rem;   /* 20px */
--text-2xl: 1.5rem;   /* 24px */
--text-3xl: 2rem;     /* 32px */
--text-4xl: 2.5rem;   /* 40px */
```

## Spacing

```css
--space-1: 0.25rem;  /* 4px */
--space-2: 0.5rem;   /* 8px */
--space-3: 0.75rem;  /* 12px */
--space-4: 1rem;     /* 16px */
--space-6: 1.5rem;   /* 24px */
--space-8: 2rem;     /* 32px */
--space-12: 3rem;    /* 48px */
--space-16: 4rem;    /* 64px */
```

## Components

### Resource Card
```css
.resource-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: var(--space-6);
  transition: all 0.2s;
}

.resource-card:hover {
  background: var(--bg-hover);
  border-color: var(--primary);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(196, 130, 90, 0.1);
}
```

### Progress Bar
```css
.progress-bar {
  height: 8px;
  background: var(--border-light);
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: var(--accent);
  transition: width 0.3s ease;
}
```

### Quiz Card
```css
.quiz-card {
  background: var(--bg-card);
  border-left: 4px solid var(--accent-blue);
  padding: var(--space-6);
  border-radius: 8px;
  margin: var(--space-4) 0;
}

.quiz-option {
  padding: var(--space-3) var(--space-4);
  border: 2px solid var(--border);
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.quiz-option:hover {
  border-color: var(--primary);
  background: var(--bg-hover);
}

.quiz-option.correct {
  border-color: var(--accent-green);
  background: rgba(74, 124, 89, 0.1);
}

.quiz-option.incorrect {
  border-color: var(--accent-red);
  background: rgba(200, 107, 90, 0.1);
}
```

### Flashcard
```css
.flashcard {
  perspective: 1000px;
  min-height: 200px;
}

.flashcard-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.flashcard.flipped .flashcard-inner {
  transform: rotateY(180deg);
}

.flashcard-front,
.flashcard-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 12px;
  padding: var(--space-8);
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.flashcard-front {
  background: var(--bg-card);
  border: 2px solid var(--primary);
}

.flashcard-back {
  background: var(--primary);
  color: white;
  transform: rotateY(180deg);
}
```

## Layout

### Mobile-first Grid
```css
.content-grid {
  display: grid;
  gap: var(--space-6);
  max-width: 1200px;
  margin: 0 auto;
  padding: var(--space-6);
}

/* Mobile: single column */
@media (min-width: 768px) {
  .content-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .content-grid {
    grid-template-columns: repeat(3, 1fr);
    padding: var(--space-8);
  }
}
```

### Sidebar Layout
```css
.layout-sidebar {
  display: grid;
  gap: var(--space-6);
}

@media (min-width: 1024px) {
  .layout-sidebar {
    grid-template-columns: 280px 1fr;
  }
}
```

## Animations

### Fade In
```css
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-in {
  animation: fadeIn 0.5s ease-out;
}
```

### Pulse (for current section)
```css
@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.6;
  }
}

.pulse {
  animation: pulse 2s ease-in-out infinite;
}
```

## Icons

Words first. Don't put emoji in headings, tabs or buttons.

## Accessibility

```css
/* Focus states */
:focus-visible {
  outline: 2px solid var(--primary);
  outline-offset: 2px;
}

/* Skip to content */
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--primary);
  color: white;
  padding: var(--space-2) var(--space-4);
  text-decoration: none;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Print Styles

```css
@media print {
  .no-print {
    display: none !important;
  }
  
  body {
    background: white;
    color: black;
  }
  
  .resource-card,
  .quiz-card {
    border: 1px solid #000;
    page-break-inside: avoid;
  }
}
```
