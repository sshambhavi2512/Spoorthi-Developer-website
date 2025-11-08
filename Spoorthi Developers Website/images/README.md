# Images Folder

Place your project images in this folder for the Spoorthi Developers website.

## Recommended Image Structure

```
images/
├── hero/
│   ├── slide1.jpg (1920x1080)
│   ├── slide2.jpg (1920x1080)
│   └── slide3.jpg (1920x1080)
├── projects/
│   ├── project1.jpg
│   ├── project2.jpg
│   ├── project3.jpg
│   └── ...
├── gallery/
│   ├── residential/
│   ├── commercial/
│   ├── villas/
│   └── ongoing/
├── about/
│   ├── company-story.jpg
│   └── team/
├── logo/
│   ├── logo.png
│   └── logo-white.png
└── background/
    └── pattern.jpg
```

## Image Guidelines

### Hero Slider Images
- **Dimensions**: 1920x1080px or higher
- **Format**: JPG
- **Size**: Optimize to < 500KB each
- **Content**: Showcase your best buildings and constructions

### Project Gallery Images
- **Dimensions**: 1200x800px minimum
- **Format**: JPG
- **Size**: Optimize to < 300KB each
- **Content**: High-quality project photos

### Logo
- **Format**: PNG (with transparency)
- **Size**: 200x80px (approx)
- **Quality**: High resolution for retina displays

### Team Photos
- **Dimensions**: 600x600px (square)
- **Format**: JPG
- **Size**: < 200KB each
- **Background**: Professional or solid color

## Image Optimization Tips

1. Use tools like TinyPNG or ImageOptim to compress images
2. Use appropriate formats:
   - JPG for photographs
   - PNG for logos and graphics with transparency
   - WebP for better compression (with JPG fallback)
3. Use responsive images with `srcset` for better performance
4. Consider lazy loading for gallery images

## How to Add Images to Your Website

### Method 1: Update CSS
Replace the gradient backgrounds in `css/style.css`:

```css
.slide:nth-child(1) {
    background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), 
                url('../images/hero/slide1.jpg');
    background-size: cover;
    background-position: center;
}
```

### Method 2: Update HTML
Add images directly in HTML:

```html
<div class="project-image">
    <img src="images/projects/project1.jpg" alt="Project Name">
</div>
```

### Method 3: Use JavaScript
Update the lightbox images array in `js/main.js`:

```javascript
const lightboxImages = [
    {
        src: 'images/gallery/residential/project1.jpg',
        title: 'Project Name',
        description: 'Project Description'
    }
];
```

## Free Stock Image Resources

If you need placeholder images for development:

- [Unsplash](https://unsplash.com/) - High-quality free images
- [Pexels](https://pexels.com/) - Free stock photos
- [Pixabay](https://pixabay.com/) - Free images and videos

Search terms: "modern building", "construction", "architecture", "real estate", "luxury home", "villa", "apartment building"

---

**Note**: Always ensure you have the rights to use any images on your website, especially if they're photos of actual properties or people.




