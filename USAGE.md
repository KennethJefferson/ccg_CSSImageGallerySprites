# Usage Guide - CSS Image Gallery & Sprites

## Quick Start

1. Open `index.html` in your browser to see the complete demo
2. Open `gallery-basic.html` for the simple gallery example
3. Open `sprites-basic.html` for the simple sprites example

## CSS Image Gallery

### Basic Implementation

```html
<div class="image-gallery">
    <img src="images/photo1.jpg" alt="Photo 1">
    <img src="images/photo2.jpg" alt="Photo 2">
    <img src="images/photo3.jpg" alt="Photo 3">
    <img src="images/photo4.jpg" alt="Photo 4">
    <img src="images/photo5.jpg" alt="Photo 5">
    <img src="images/photo6.jpg" alt="Photo 6">
</div>
```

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

### Customizing the Gallery

#### Change Number of Columns

```css
/* 4 columns */
.image-gallery {
    grid-template-columns: repeat(4, 1fr);
}

/* 2 columns */
.image-gallery {
    grid-template-columns: repeat(2, 1fr);
}

/* Mixed column widths */
.image-gallery {
    grid-template-columns: 2fr 1fr 1fr;
}
```

#### Adjust Spacing

```css
.image-gallery {
    grid-gap: 20px;           /* Equal row and column gap */
    /* OR */
    grid-row-gap: 10px;       /* Just row gap */
    grid-column-gap: 15px;    /* Just column gap */
}
```

#### Responsive Gallery

```css
.image-gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-gap: 10px;
}

/* Tablet */
@media (max-width: 768px) {
    .image-gallery {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Mobile */
@media (max-width: 480px) {
    .image-gallery {
        grid-template-columns: 1fr;
    }
}
```

### Adding Image Captions

```html
<div class="image-gallery">
    <div class="gallery-item">
        <img src="images/photo1.jpg" alt="Photo 1">
        <div class="caption">Mountain View</div>
    </div>
    <!-- More items... -->
</div>
```

```css
.gallery-item {
    overflow: hidden;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.gallery-item img {
    width: 100%;
    height: auto;
    display: block;
}

.caption {
    padding: 10px;
    text-align: center;
    background: #f5f5f5;
}
```

## CSS Sprites

### Basic Implementation

**HTML:**
```html
<img id="home" src="images/transparent.gif" width="1" height="1" alt="Home">
<img id="back" src="images/transparent.gif" width="1" height="1" alt="Back">
```

**CSS:**
```css
#home {
    width: 46px;
    height: 44px;
    background: url('images/icons-sprite.png') 0 0 no-repeat;
}

#back {
    width: 43px;
    height: 44px;
    background: url('images/icons-sprite.png') -50px 0 no-repeat;
}
```

### Understanding Background Position

```
Sprite Sheet Layout:
+-------+-------+-------+-------+
| home  | back  | fwd   | gear  |
| 0,0   | 50,0  | 100,0 | 150,0 |
+-------+-------+-------+-------+

To show 'back' icon, move background LEFT by 50px:
background-position: -50px 0;

The negative value "pulls" the image to the left,
bringing the second icon into the visible area.
```

### Creating a Sprite Sheet

1. **Gather your icons** - Same size works best (e.g., 44x44px)
2. **Arrange horizontally** - With consistent spacing (e.g., 50px apart)
3. **Save as PNG** - Preserves transparency
4. **Document positions** - Note each icon's X offset

Example sprite creation in CSS terms:
```
Icon 1 (home):     position 0, 0
Icon 2 (back):     position 50, 0
Icon 3 (forward):  position 100, 0
Icon 4 (settings): position 150, 0
```

### Alternative: Using Divs

```html
<div class="icon icon-home"></div>
<div class="icon icon-back"></div>
```

```css
.icon {
    display: inline-block;
    width: 44px;
    height: 44px;
    background: url('images/icons-sprite.png') no-repeat;
}

.icon-home { background-position: 0 0; }
.icon-back { background-position: -50px 0; }
```

### Sprites with Hover States

Create a sprite with normal and hover states stacked vertically:

```
+-------+-------+  Row 1: Normal states (y = 0)
| icon1 | icon2 |
+-------+-------+
| icon1 | icon2 |  Row 2: Hover states (y = -44px)
+-------+-------+
```

```css
.icon-home {
    background: url('icons-with-hover.png') 0 0 no-repeat;
}

.icon-home:hover {
    background-position: 0 -44px;
}
```

## Common Patterns

### Navigation Bar with Sprites

```html
<nav class="sprite-nav">
    <a href="#" class="nav-home"><span>Home</span></a>
    <a href="#" class="nav-gallery"><span>Gallery</span></a>
    <a href="#" class="nav-about"><span>About</span></a>
</nav>
```

```css
.sprite-nav a {
    display: inline-block;
    padding: 10px 20px 10px 50px;
    position: relative;
    text-decoration: none;
}

.sprite-nav a::before {
    content: '';
    position: absolute;
    left: 10px;
    top: 50%;
    transform: translateY(-50%);
    width: 32px;
    height: 32px;
    background: url('nav-sprite.png') no-repeat;
}

.nav-home::before { background-position: 0 0; }
.nav-gallery::before { background-position: -40px 0; }
.nav-about::before { background-position: -80px 0; }
```

### Social Media Icons

```css
.social-icon {
    display: inline-block;
    width: 44px;
    height: 44px;
    background: url('social-sprite.png') no-repeat;
    text-indent: -9999px;
}

.social-facebook { background-position: 0 0; }
.social-twitter { background-position: -50px 0; }
.social-instagram { background-position: -100px 0; }
.social-linkedin { background-position: -150px 0; }
```

## Troubleshooting

### Gallery Images Not Displaying

1. Check image paths are correct
2. Verify images exist in the images folder
3. Check for typos in file extensions

### Sprites Not Showing

1. Verify the sprite sheet path is correct
2. Check width/height match your icon size
3. Ensure background-position values are negative (for moving left/up)
4. Include `no-repeat` to prevent tiling

### Images Look Pixelated

1. Use SVG sprites for scalable icons
2. Provide 2x resolution for retina displays
3. Use CSS `background-size` for scaling:
   ```css
   background-size: 200px auto; /* Scale sprite */
   ```

## Best Practices

1. **Gallery**: Use `object-fit: cover` for consistent image sizing
2. **Sprites**: Keep icons the same size for easier positioning
3. **Performance**: Compress sprite sheets before deployment
4. **Accessibility**: Always include alt text for images
5. **Responsive**: Use media queries to adjust columns and icon sizes
