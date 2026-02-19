# Image Resize Feature - Complete Guide

## 📸 Perfect for Product Photography

The Resize tab is specifically designed for e-commerce and product photography workflows, particularly for **clothing** and **jewelry** items with models.

---

## 🎯 Quick Start

### Single Image
1. Click **Browse** next to "Single Image"
2. Select your product photo
3. Preview appears automatically
4. Choose resize method and dimensions
5. Select output folder
6. Click **Start Resize**

### Batch Processing
1. Click **Browse** next to "Batch Folder"
2. Select folder containing all product images
3. Use ◀/▶ buttons to preview images
4. Configure resize settings once for all images
5. Click **Start Resize**

---

## 🔧 Resize Methods Explained

### 1️⃣ Fixed Size
**Best for:** Consistent dimensions required

```
Input: Various sizes (e.g., 1920x1080, 1500x2000)
Output: All images exactly 800x800
Use case: E-commerce thumbnails
```

**Settings:**
- Width: Target width in pixels
- Height: Target height in pixels

⚠️ **Warning:** May distort images if aspect ratios differ

---

### 2️⃣ Maintain Aspect Ratio (with Padding)
**Best for:** Preserving image quality without distortion

```
Input: Portrait 1000x1500 or Landscape 1500x1000
Output: All 1200x1200 with padding
Use case: Product listings with consistent sizes
```

**Padding Options:**
- **White** - Clean, professional (best for jewelry)
- **Black** - Modern, elegant (best for fashion)
- **Gray** - Neutral background
- **Blur** - Artistic, uses blurred image as background

**Example:**
```
Original: 900x1200 (portrait)
Target: 1000x1000
Result: 750x1000 image centered with 125px padding on each side
```

---

### 3️⃣ Scale by Percentage
**Best for:** Proportional resizing

```
Input: 3000x4000 product shot
Percentage: 50%
Output: 1500x2000 (half size)
Use case: Optimizing file sizes for web
```

**Common Percentages:**
- 50% - Half size
- 75% - Three-quarters
- 25% - Quarter size

---

### 4️⃣ Smart Crop
**Best for:** Centered products, removing excess background

```
Input: 1920x1080 with product in center
Target: 1000x1000 square
Result: Intelligently crops to center, then resizes
Use case: Jewelry close-ups, clothing details
```

**How it works:**
1. Calculates aspect ratio difference
2. Crops excess from edges (not center)
3. Resizes to target dimensions
4. No distortion or padding

---

## 💎 Use Cases for Product Photography

### Jewelry Items
```yaml
Method: Maintain Aspect Ratio
Dimensions: 1200x1200
Padding: White or Blur
Quality: 95
Format: JPG
```

### Clothing with Models
```yaml
Method: Smart Crop or Maintain Aspect Ratio
Dimensions: 1000x1500 (portrait)
Padding: White or Black
Quality: 95
Format: JPG
```

### Accessories
```yaml
Method: Fixed Size
Dimensions: 800x800
Quality: 90
Format: WEBP (smaller files)
```

### Bulk Catalog
```yaml
Method: Scale by Percentage
Percentage: 50%
Quality: 85
Format: Same as input
```

---

## ⚙️ Output Settings

### Quality (1-100)
- **95-100:** High quality, larger files (print, hero images)
- **85-95:** Excellent quality, balanced size (e-commerce standard)
- **70-85:** Good quality, smaller files (thumbnails)
- **1-70:** Lower quality, smallest files (previews only)

### Output Formats
- **Same as input:** Maintains original format
- **JPG:** Best compatibility, smaller files
- **PNG:** Lossless, transparency support
- **WEBP:** Modern format, smallest size with high quality

### Filename Prefix
Adds prefix to output filenames:
```
Input: necklace_gold.jpg
Prefix: product_1200x1200_
Output: product_1200x1200_necklace_gold.jpg
```

---

## 📊 Workflow Examples

### Example 1: New Product Batch
**Scenario:** 50 jewelry photos, various sizes, need consistent 1000x1000

```
1. Select batch folder with all 50 images
2. Method: Maintain Aspect Ratio
3. Dimensions: 1000x1000
4. Padding: White
5. Quality: 95
6. Format: JPG
7. Prefix: jewelry_1k_
8. Start Resize → All 50 processed in minutes
```

### Example 2: Optimize Existing Catalog
**Scenario:** 200 images at 3000px, need 1500px for faster loading

```
1. Select batch folder
2. Method: Scale by Percentage
3. Percentage: 50
4. Quality: 90
5. Format: Same as input
6. Prefix: optimized_
7. Start Resize → Website loads faster
```

### Example 3: Create Thumbnails
**Scenario:** Create 400x400 thumbnails from product shots

```
1. Select batch folder
2. Method: Smart Crop (if products are centered)
   OR Maintain Aspect Ratio (if compositions vary)
3. Dimensions: 400x400
4. Quality: 85
5. Format: WEBP
6. Prefix: thumb_
7. Start Resize
```

---

## 🎨 Tips for Best Results

### For Jewelry:
- Use **white padding** for clean, professional look
- High quality (95+) to preserve detail
- Consider **blur padding** for artistic shots
- Use Smart Crop for close-ups

### For Clothing:
- **Black or white padding** depending on brand aesthetic
- Maintain Aspect Ratio for full-body shots
- Smart Crop for detail shots (fabric, buttons)
- Consistent dimensions across catalog

### For Mixed Product Types:
- Test one image first before batch processing
- Preview images to ensure method works for all
- Consider separate batches for different product types
- Keep originals as backup

---

## 🚀 Performance Tips

1. **Close other programs** when processing large batches
2. **SSD storage** for faster read/write
3. **Process in batches of 100-200** for very large catalogs
4. **Monitor progress bar** - don't close app during processing
5. **Use Stop button** if you need to cancel

---

## ⚠️ Common Issues & Solutions

### Images look distorted
❌ Problem: Using Fixed Size on mixed aspect ratios  
✅ Solution: Use Maintain Aspect Ratio or Smart Crop

### File sizes too large
❌ Problem: Quality set too high or using PNG  
✅ Solution: Lower quality to 85-90, use JPG or WEBP

### Products off-center after resize
❌ Problem: Smart Crop used on off-center products  
✅ Solution: Use Maintain Aspect Ratio instead

### Processing very slow
❌ Problem: Too many large images at once  
✅ Solution: Process in smaller batches, close other apps

---

## 📝 Checklist Before Batch Resize

- [ ] Backup originals in separate folder
- [ ] Test on 1-2 images first
- [ ] Verify output folder is correct
- [ ] Check quality setting is appropriate
- [ ] Ensure disk has enough space
- [ ] Preview a few images in the batch
- [ ] Output format matches requirements

---

## 🎓 Advanced Techniques

### Creating Multiple Sizes
Process the same batch multiple times with different settings:
1. 1st pass: 1200x1200 for main images (prefix: `main_`)
2. 2nd pass: 600x600 for listings (prefix: `list_`)
3. 3rd pass: 200x200 for thumbnails (prefix: `thumb_`)

### Blur Padding for Premium Look
```
Method: Maintain Aspect Ratio
Padding: Blur
Creates artistic background from image itself
Perfect for: Hero images, featured products
```

### Batch with Quality Tiers
- High-res originals: Keep unchanged
- Web display: 50% scale, quality 90
- Thumbnails: 400x400 fixed, quality 85

---

## 📧 Need Help?

- Check console output for error messages
- Verify input images are valid formats
- Ensure you have write permissions to output folder
- Try processing a single image first to isolate issues

---

**Happy Resizing! 📸✨**
