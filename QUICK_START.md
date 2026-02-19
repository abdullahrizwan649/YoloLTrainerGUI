# Quick Start Guide - Image Resize Feature

## 🚀 5-Minute Tutorial

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Run Application
```bash
python main.py
```

### Step 3: Open Resize Tab
Click on the **"Resize"** tab in the application

---

## 📸 Your First Resize

### Scenario: Resize a Single Product Photo

1. **Select Image**
   - Click "Browse" button next to "Single Image"
   - Choose your product photo
   - Preview appears automatically

2. **Choose Method**
   - Select "Maintain Aspect Ratio (with padding)"
   - This prevents distortion!

3. **Set Dimensions**
   - Width: `1000`
   - Height: `1000`
   - Padding Color: Choose `white` (clean look)

4. **Configure Output**
   - Click "Browse" next to "Output Folder"
   - Select where to save resized image
   - Filename Prefix: `resized_`
   - Quality: `95` (high quality)
   - Format: `Same as input`

5. **Start Resizing**
   - Click green **"Start Resize"** button
   - Watch progress bar
   - Done! Click "Open Output" to see result

---

## 📦 Your First Batch Resize

### Scenario: Resize 20 Product Photos at Once

1. **Organize Your Images**
   - Put all 20 images in one folder
   - Example: `C:\Photos\Products\`

2. **Select Batch Folder**
   - In Resize tab, click "Browse" next to "Batch Folder"
   - Select your folder with 20 images
   - You'll see: "20 images selected"

3. **Preview Images**
   - Use ◀ Previous / Next ▶ buttons to preview
   - Check that all images look correct

4. **Configure Resize**
   ```
   Method: Maintain Aspect Ratio
   Width: 1200
   Height: 1200
   Padding: White
   Quality: 95
   Format: JPG
   Prefix: product_1200_
   ```

5. **Select Output Folder**
   - Create new folder: `C:\Photos\Resized\`
   - Select it as output

6. **Start Batch Resize**
   - Click "Start Resize"
   - Watch progress: "Processing [1/20]..."
   - All 20 images processed automatically!

---

## 🎯 Common Tasks

### Task 1: Make Square Thumbnails
```
Method: Smart Crop
Dimensions: 400 x 400
Quality: 85
Format: JPG
Use: E-commerce thumbnails
```

### Task 2: Optimize for Web (Reduce Size)
```
Method: Scale by Percentage
Percentage: 50
Quality: 90
Format: WEBP
Use: Faster website loading
```

### Task 3: Professional Product Shots
```
Method: Maintain Aspect Ratio
Dimensions: 1500 x 1500
Padding: White or Blur
Quality: 95
Format: JPG
Use: Main product listings
```

### Task 4: Instagram-Ready Images
```
Method: Smart Crop
Dimensions: 1080 x 1080
Quality: 90
Format: JPG
Use: Social media posts
```

---

## ⚡ Keyboard Shortcuts & Tips

### Navigation
- Preview images: Use Previous/Next buttons
- Quick select: Double-click path entries to edit

### Best Practices
1. ✅ Always backup originals first
2. ✅ Test on 1 image before batch processing
3. ✅ Use descriptive filename prefixes
4. ✅ Check preview before starting
5. ✅ Keep console log visible for errors

### Settings to Remember
- **Jewelry:** White padding, 1200x1200, Quality 95
- **Clothing:** Smart Crop or Black padding, 1000x1500
- **Web optimization:** 50% scale, Quality 85-90
- **Thumbnails:** 400x400, Quality 80-85

---

## 🔧 Troubleshooting

### "No images selected"
→ Browse for an image or folder first

### Images look stretched
→ Use "Maintain Aspect Ratio" instead of "Fixed Size"

### File size too large
→ Lower quality to 85-90 or use WEBP format

### Can't find output folder
→ Click "Open Output" button after resize completes

---

## 📊 Sample Workflows

### E-commerce Store Setup
```bash
# Step 1: Main product images
Method: Maintain Aspect Ratio
Dimensions: 1500x1500
Prefix: main_

# Step 2: Listing thumbnails
Method: Smart Crop  
Dimensions: 600x600
Prefix: list_

# Step 3: Cart thumbnails
Method: Smart Crop
Dimensions: 200x200
Prefix: thumb_
```

### Photography Portfolio
```bash
# Landscape photos
Method: Maintain Aspect Ratio
Dimensions: 1920x1080
Padding: Blur
Prefix: portfolio_

# Portrait photos  
Method: Maintain Aspect Ratio
Dimensions: 1080x1920
Padding: Blur
Prefix: portfolio_
```

---

## 🎓 Video Tutorial (Coming Soon)

Watch our video walkthrough at: [YouTube Link]

---

## 💡 Pro Tips

1. **Batch in groups of 50-100** for better performance
2. **Name output folders by date** (e.g., `resized_2025_02_19`)
3. **Use different prefixes** for different resize settings
4. **Keep quality 90+** for print, 80-90 for web
5. **Test Smart Crop** on centered products first

---

## 🚀 Next Steps

Once comfortable with basics:
1. Read the full [RESIZE_GUIDE.md](RESIZE_GUIDE.md)
2. Explore the Training and Inference tabs
3. Experiment with different padding colors
4. Try creating multiple size variants

---

## 📧 Get Help

- Check the console log for error messages
- Read [RESIZE_GUIDE.md](RESIZE_GUIDE.md) for detailed info
- Open GitHub issue for bugs
- Share your results!

---

**You're ready to resize! 🎉**

Start with a single image, then move to batch processing once confident.
