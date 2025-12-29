# CLAUDE.md - AI Assistant Guide

## Project Overview

This is a beginner-level CSS project demonstrating two techniques:
1. CSS Image Gallery using CSS Grid
2. CSS Sprites for optimized icon loading

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Grid layout, background positioning
- No JavaScript required
- No build tools or dependencies

## Key Files

| File | Purpose |
|------|---------|
| `index.html` | Main demo with all features |
| `gallery-basic.html` | Simple gallery from transcript |
| `sprites-basic.html` | Simple sprites from transcript |
| `styles.css` | Main stylesheet |
| `images/` | Sprite sheets and placeholder images |

## Core Concepts

### CSS Grid Gallery
```css
.image-gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-gap: 10px;
}
```

### CSS Sprites
```css
#icon {
    width: 46px;
    height: 44px;
    background: url('sprite.png') -50px 0 no-repeat;
}
```

## When Modifying This Project

### Adding Gallery Images
1. Add images to `images/` folder
2. Add `<img>` tags inside `.image-gallery` div
3. Images auto-arrange via CSS Grid

### Adding Sprite Icons
1. Add icon to sprite sheet at known position
2. Create CSS rule with correct `background-position`
3. Use negative values to shift visible area

### Changing Column Count
Edit the `repeat(X, 1fr)` value in `grid-template-columns`

## Common Tasks

### Make gallery 4 columns
```css
grid-template-columns: repeat(4, 1fr);
```

### Add new sprite icon at position 200px
```css
#new-icon {
    width: 44px;
    height: 44px;
    background: url('sprite.png') -200px 0 no-repeat;
}
```

## Testing

1. Open HTML files directly in browser
2. Or use VS Code Live Server extension
3. Check responsive behavior at different widths

## No Build Required

This project runs directly in the browser without:
- npm install
- Build commands
- Local server (optional but helpful)
