# CSS Image Gallery & Sprites

A beginner-level project demonstrating CSS Grid layout for image galleries and the CSS Sprites technique for optimized image loading.

## Overview

This project covers two important CSS techniques:

1. **CSS Image Gallery** - Creating responsive image grids using CSS Grid
2. **CSS Sprites** - Combining multiple images to reduce HTTP requests

## Project Structure

```
Project_CSSImageGallerySprites/
├── index.html           # Main demo page with all features
├── gallery-basic.html   # Simple gallery example from transcript
├── sprites-basic.html   # Simple sprites example from transcript
├── styles.css           # Main stylesheet
├── images/
│   ├── transparent.gif  # Placeholder for sprite img src
│   ├── icons-sprite.png # Navigation icons sprite sheet
│   ├── social-sprite.png# Social media icons sprite
│   ├── nav-sprite.png   # Navigation bar sprite
│   └── photo[1-6].jpg   # Gallery placeholder images
├── README.md            # This file
├── USAGE.md             # Detailed usage instructions
├── CHANGELOG.md         # Version history
└── CLAUDE.md            # AI assistant instructions
```

## Key Concepts

### CSS Image Gallery

```css
.image-gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: auto;
    grid-gap: 10px;
}

.image-gallery img {
    width: 23vw;
    height: auto;
}
```

**Key Properties:**
- `display: grid` - Enable CSS Grid layout
- `grid-template-columns: repeat(3, 1fr)` - Create 3 equal columns
- `grid-gap` - Add spacing between items
- `vw` units - Responsive sizing based on viewport width

### CSS Sprites

```css
#home {
    width: 46px;
    height: 44px;
    background: url('icons-sprite.png') 0 0;
}

#back {
    width: 43px;
    height: 44px;
    background: url('icons-sprite.png') -91px 0;
}
```

**Key Properties:**
- `background: url()` - Reference the sprite sheet
- `background-position` - Negative values to show specific icon
- Fixed `width` and `height` to match icon size

## Getting Started

### Prerequisites

- A web browser (Chrome, Firefox, Safari, Edge)
- A text editor for viewing/editing files
- Optional: A local web server for development

### Viewing the Project

1. **Direct Opening**: Double-click `index.html` to open in browser
2. **VS Code Live Server**: Right-click `index.html` → "Open with Live Server"
3. **Python Server**:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`

### Creating Sprite Images

If you need to create your own sprite sheets:

1. **Online Tools**:
   - [CSS Sprite Generator](https://www.toptal.com/developers/css/sprite-generator)
   - [Sprite Cow](http://www.spritecow.com/)

2. **Image Editor**:
   - Open your icons in Photoshop/GIMP
   - Arrange them horizontally with consistent spacing
   - Export as PNG with transparency

3. **Recommended Layout**:
   ```
   |icon1|icon2|icon3|icon4|
   |  0  | 50px|100px|150px|
   ```

## Browser Support

All techniques used are supported in modern browsers:

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| CSS Grid | 57+ | 52+ | 10.1+ | 16+ |
| background-position | All | All | All | All |
| vw units | 20+ | 19+ | 6+ | 12+ |

## Learning Objectives

After completing this project, you will understand:

1. How to create responsive image galleries with CSS Grid
2. The `repeat()` function and `fr` unit in CSS Grid
3. Why CSS sprites reduce HTTP requests
4. How `background-position` works with negative values
5. When to use sprite techniques (icons, navigation)

## Related Topics

- CSS Grid Layout (MDN)
- CSS Sprites (CSS-Tricks)
- Image Optimization Techniques
- Web Performance Best Practices

## Course Reference

This project is part of the **Java Fullstack Developer Specialization** on Coursera.

**Module**: Frontend Development for Java Full-Stack
**Section**: Introduction to HTML & CSS
**Topic**: CSS Design - Image Gallery and Sprites

## License

This project is for educational purposes as part of the Coursera course.
