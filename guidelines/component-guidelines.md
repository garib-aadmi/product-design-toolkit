
# UI Component Guidelines

A practical reference for designing consistent, reusable and accessible interface components.

## 1. Buttons

### Variants
- Primary: Main action on a screen.
- Secondary: Supporting action.
- Tertiary: Low-emphasis action.
- Destructive: Irreversible or dangerous actions.

### States
- Default
- Hover
- Focus
- Pressed
- Disabled
- Loading

### Guidelines
- Use clear, action-oriented labels.
- Maintain consistent button heights.
- Provide visible focus indicators.
- Avoid multiple competing primary actions.

## 2. Input Fields

### Types
- Text input
- Email input
- Password input
- Search input
- Number input
- Textarea

### States
- Default
- Focus
- Filled
- Error
- Disabled
- Read-only

### Guidelines
- Always provide a visible label.
- Use placeholders only for examples or hints.
- Show validation messages near the field.
- Explain how users can resolve errors.

## 3. Cards

### Types
- Information card
- Product card
- Profile card
- Statistics card
- Action card

### Guidelines
- Establish clear content hierarchy.
- Use consistent internal spacing.
- Make clickable areas obvious.
- Avoid unnecessary visual decoration.

## 4. Modals and Dialogs

### Guidelines
- Use dialogs for focused tasks.
- Provide a clear title and description.
- Include an obvious close or cancel action.
- Keep keyboard focus within modal dialogs.
- Return focus to the triggering element after closing.
- Confirm destructive actions.

## 5. Navigation

### Types
- Top navigation
- Side navigation
- Bottom navigation
- Breadcrumbs
- Tabs

### Guidelines
- Clearly identify the current location.
- Use consistent navigation labels.
- Preserve navigation patterns across screens.
- Support keyboard navigation.

## 6. Component Documentation Template

Document every reusable component using this structure:

- Component name
- Purpose
- Variants
- Properties
- Interaction states
- Responsive behaviour
- Accessibility requirements
- Usage examples
- Do's and Don'ts

## 7. Quality Checklist

- [ ] Component has a clear purpose.
- [ ] Variants are documented.
- [ ] All interaction states are defined.
- [ ] Keyboard accessibility is supported.
- [ ] Responsive behaviour is considered.
- [ ] Visual hierarchy is consistent.
- [ ] Usage guidance is provided.
