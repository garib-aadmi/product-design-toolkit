# Design Tokens

Design tokens are named values for visual decisions so that products can stay consistent across screens and platforms.

## Usage
- Prefer semantic tokens (for example `--color-danger`) in components.
- Keep raw palette values in the token source.
- Use spacing increments consistently rather than arbitrary values.
- Check text contrast and focus visibility in every theme.
- Document token changes in pull requests.

## Accessibility
The starter palette is not a guarantee of WCAG compliance in every pairing. Test actual foreground/background combinations before shipping. Never communicate status through color alone.
