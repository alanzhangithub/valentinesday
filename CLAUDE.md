# Design System Worktree

**Branch:** `feature/design-system`
**Parent doc:** See `/home/alanzhang/valentinesday/CLAUDE.md` for project overview

## Your Mission

Set up the visual foundation for Meedobeedo v2.0:
- shadcn/ui component library
- Color palette and theme
- Base layout components
- Meedo/Beedo SVG stickers

## Key Files to Create/Modify

```
src/
├── components/
│   ├── ui/              # shadcn components
│   ├── layout/
│   │   ├── Navigation.tsx
│   │   └── PageWrapper.tsx
│   └── ...
├── lib/
│   └── utils.ts         # cn() helper for shadcn
public/
├── stickers/
│   ├── meedo-default.svg
│   ├── meedo-waving.svg
│   ├── beedo-default.svg
│   ├── beedo-waving.svg
│   └── ...
```

## Design Guidelines

### Components
- Use shadcn/ui as the foundation
- Keep the existing custom fonts (carrots, cheeky)
- Clean, modern aesthetic

### Stickers
- Based on existing `/public/meedo.png` and `/public/beedo.png`
- Simple black and white, round body, cat ears, big eyes, striped tail
- Beedo has a bow
- Different poses: default, waving, excited, sad, etc.
- SVG format for scalability

### Colors
- Primary: Black (#000000) and White (#FFFFFF)
- Accents: Soft pastels (pink, blue, yellow - muted tones)
- Background: White or very light gray

## Remember

- The contrast between clean UI and hand-drawn illustrations IS the aesthetic
- Don't over-design - keep it simple and cute
- Stickers should be easily replaceable (clear naming, organized folder)
