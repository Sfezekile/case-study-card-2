# Case Study: Interactive Profile Card Component

## Overview

A lightweight, responsive profile card built with pure HTML and CSS. The card features a hover-activated image zoom effect, a clean rounded layout, and a minimal content section — demonstrating how subtle interactivity can be achieved without any JavaScript.

**Live Demo:** [sfezekile.github.io/case-study-card-2](https://sfezekile.github.io/case-study-card-2/)

---

## The Problem

A common UI challenge is displaying a profile or character card that feels engaging and alive without overcomplicating the implementation. The goal was to create a card that:

- Has a defined, polished structure
- Responds to user interaction in a visually satisfying way
- Stays readable and clean at a fixed size
- Requires zero JavaScript

---

## Solution & Implementation

### HTML Structure

The markup uses a three-layer nesting pattern inside `.card`:

```
.card
 └── .cover
 │    └── .img       ← the zoomable image layer
 └── .content        ← title and subtitle text
```

Separating `.cover` from `.img` is a deliberate choice. `.cover` acts as a **clipping container** (`overflow: hidden`), while `.img` is free to scale beyond its bounds on hover. This is what creates the zoom-within-bounds illusion.

### CSS Techniques

#### 1. Zoom-on-Hover with `transform: scale()`
```css
.img:hover {
    transform: scale(1.5);
}
```
Scaling `.img` inside an `overflow: hidden` parent means the image grows but never breaks out of the card visually.

#### 2. Controlled Zoom Origin
```css
transform-origin: top center;
```
Anchoring the scale to the top center ensures the zoom feels natural — the top of the image stays in place while the bottom grows downward, keeping the subject in frame.

#### 3. Smooth Transition
```css
transition: transform 0.3s ease;
```
A 300ms ease curve makes the zoom feel fluid rather than jarring.

#### 4. Full Viewport Centering
```css
body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```
The body uses flexbox to center the card both horizontally and vertically on any screen size.

---

## Key Design Decisions

| Decision | Reason |
|---|---|
| Fixed card size (300×450px) | Predictable layout; prevents content reflow |
| `border-radius: 25px` on card, `15px` on image | Softer radius on the image keeps visual hierarchy clear |
| `background-size: cover` on `.img` | Ensures the image always fills the frame regardless of source dimensions |
| Text color `#fff` on blue background | High contrast for readability without extra styling |
| No JavaScript | Keeps the component dependency-free and instantly portable |

---

## File Structure

```
case-study-card-2/
├── index.html
├── style.css
└── Tourist Pigeon.jpeg
```

---

## Potential Improvements

- **Responsive sizing** — swap fixed `px` dimensions for `vw`/`vh` or `clamp()` values for better scaling across screen sizes.
- **Accessible focus state** — add `:focus-visible` styles so keyboard users get the same zoom feedback as mouse users.
- **Image via `<img>` tag** — using an `<img>` element instead of a CSS `background-image` improves semantic HTML and allows meaningful `alt` text for screen readers.
- **Custom property theming** — extracting the blue background and border radii into CSS custom properties (variables) would make the card easy to reskin.
- **Dark/light mode support** — a `prefers-color-scheme` media query could adapt the card's palette automatically.

---

## What This Demonstrates

This project is a concise example of how **CSS alone can handle meaningful interactivity**. The zoom effect, centering layout, and clipped overflow are all achieved with well-composed CSS rules — no libraries, no scripts, no frameworks.
