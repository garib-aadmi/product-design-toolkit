# Design Tokens

Design tokens are named values that represent visual design decisions. They help maintain consistency across products, screens and platforms while making design systems easier to scale and maintain.

This toolkit provides a structured token system in JSON and CSS formats.

## Token Structure

The token system is organised into the following categories:

| Category | Purpose |
|---|---|
| Brand Colors | Primary brand color palette |
| Neutral Colors | Text, surfaces, borders and backgrounds |
| Semantic Colors | Success, warning, danger and information states |
| Theme Tokens | Light and dark theme values |
| Typography | Font families, sizes, weights and line heights |
| Spacing | Consistent layout and component spacing |
| Border Radius | Consistent corner treatments |
| Shadows | Elevation and depth |
| Border Width | Consistent border thickness |
| Breakpoints | Responsive layout reference values |
| Motion | Animation durations and easing |
| Z-index | Layering and stacking order |

## Getting Started

### 1. Use the CSS tokens

Import the CSS file into your project:

```css
@import "./tokens.css";
```

You can then use the variables in your styles:

```css
.button {
  background: var(--color-brand-600);
  color: var(--color-neutral-0);
  padding: var(--space-3) var(--space-4);
  border-radius: var(--radius-md);
  font-size: var(--font-size-md);
}
```

### 2. Use semantic colors

Prefer semantic tokens when communicating interface states:

```css
.success-message {
  color: var(--color-success);
}

.error-message {
  color: var(--color-danger);
}

.warning-message {
  color: var(--color-warning);
}
```

Avoid using arbitrary color values when an existing token serves the same purpose.

### 3. Apply the dark theme

The CSS supports a dark theme through the `data-theme` attribute:

```html
<html data-theme="dark">
```

Theme-aware components should use semantic theme variables:

```css
.card {
  background: var(--theme-surface);
  color: var(--theme-text-primary);
  border: 1px solid var(--theme-border);
}
```

For the light theme, use the default root values or set `data-theme="light"`.

## Usage Principles

- Prefer semantic tokens in components instead of hardcoded values.
- Use the JSON file as the structured token reference.
- Keep CSS variables aligned with the JSON token definitions.
- Follow the spacing scale rather than introducing arbitrary spacing values.
- Use consistent typography sizes, weights and line heights.
- Use radius and shadow tokens to maintain consistent component styling.
- Document token additions, changes and removals in pull requests.
- Avoid creating duplicate tokens for the same design purpose.

## Responsive Design

Use the breakpoint values as shared reference points when building responsive layouts.

Example:

```css
@media (min-width: 768px) {
  .container {
    padding: var(--space-8);
  }
}
```

Note: CSS custom properties cannot be used directly as media-query breakpoint values. Use the documented pixel values in media queries or generate breakpoints through a build-time token workflow.

## Accessibility

The starter palette is not a guarantee of WCAG compliance in every color pairing.

- Test actual foreground and background combinations for sufficient contrast.
- Ensure interactive elements have visible focus states.
- Never communicate status through color alone.
- Maintain readable typography and appropriate line heights.
- Respect reduced
