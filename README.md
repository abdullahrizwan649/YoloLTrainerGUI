# YOLO Live Trainer & Infer Pro + Image Resizer

![Screenshot 2025-04-04 193214](https://github.com/user-attachments/assets/ed0c9742-a1e3-415d-9c19-a25a28df6e12)

A comprehensive desktop application for training YOLO models, running inference, and resizing images - all through an intuitive GUI. Perfect for product photography, e-commerce, and machine learning workflows.

## ✨ Features

### 🎯 Training Tab
- Train YOLOv8 models with real-time monitoring
- Live metrics: Loss curves, mAP scores, epoch progress
- System resource monitoring (CPU, RAM, GPU)
- Resume training from checkpoints
- Customizable hyperparameters

### 🔍 Inference Tab
- Run object detection on images and videos
- Live preview of detection results
- Adjustable confidence and IoU thresholds
- Video progress tracking
- Save annotated results

### 🖼️ **Image Resize Tab (NEW!)**
Perfect for product photography preprocessing:

#### Resize Methods:
1. **Fixed Size** - Resize to exact dimensions
2. **Maintain Aspect Ratio** - Resize with padding (white/black/gray/blur)
3. **Scale by Percentage** - Proportional scaling
4. **Smart Crop** - Intelligent cropping for product photos

#### Features:
- ✅ Single image or batch folder processing
- ✅ Live image preview with navigation
- ✅ Multiple output formats (JPG, PNG, WEBP)
- ✅ Quality control (1-100)
- ✅ Custom filename prefixes
- ✅ Real-time progress tracking
- ✅ Perfect for clothes and jewelry product shoots

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- CUDA-capable GPU (optional, for faster training)

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/Abdullah-Noor557/YoloLTrainerGUI.git
cd YoloLTrainerGUI
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Run the application**
```bash
python main.py
```

## 📦 Requirements

See `requirements.txt` for full list:
- customtkinter - Modern GUI framework
- ultralytics - YOLOv8 framework
- opencv-python - Image/video processing
- PIL/Pillow - Image manipulation
- matplotlib - Real-time plotting
- psutil - System monitoring
- torch & torchvision - Deep learning backend

## 🎨 Usage

### Training YOLO Models
1. Switch to **Train** tab
2. Select your dataset YAML file
3. Choose model size (yolov8n/s/m/l/x) or custom weights
4. Configure epochs, batch size, image size
5. Click **Start Training**
6. Monitor live metrics and plots

### Running Inference
1. Switch to **Infer** tab
2. Select trained model weights (.pt file)
3. Choose image or video source
4. Adjust confidence and IoU thresholds
5. Click **Run Inference**
6. View results in real-time

### Resizing Images (Product Photography)
1. Switch to **Resize** tab
2. **Select Input:**
   - Single image: Click "Browse" under Single Image
   - Batch: Click "Browse" under Batch Folder
3. **Choose Resize Method:**
   - **Fixed Size**: Enter width & height (e.g., 640x640)
   - **Aspect Ratio**: Enter dimensions + choose padding color
   - **Percentage**: Enter scale percentage (e.g., 50%)
   - **Smart Crop**: Best for centered products
4. **Configure Output:**
   - Select output folder
   - Choose format (JPG/PNG/WEBP)
   - Set quality (95 recommended)
   - Add filename prefix
5. Click **Start Resize**
6. Monitor progress and preview results

### Example: Jewelry Product Photos
```
Input: Raw product shots (various sizes)
Method: Smart Crop or Aspect Ratio with white padding
Dimensions: 1000x1000 (for e-commerce)
Format: JPG
Quality: 95
Prefix: product_
```

## 🛠️ Advanced Features

- **Dark/Light Theme** - Toggle in training tab
- **System Monitoring** - Real-time CPU/RAM/GPU usage
- **Batch Processing** - Process hundreds of images at once
- **Stop/Resume** - Cancel operations safely anytime
- **Results Folders** - Quick access to output directories

## 📊 Supported Formats

**Images**: JPG, JPEG, PNG, BMP, WEBP, TIF, TIFF  
**Videos**: MP4, AVI, MOV, MKV, WMV, FLV, WEBM  
**Models**: YOLOv8n, YOLOv8s, YOLOv8m, YOLOv8l, YOLOv8x, Custom .pt weights

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Built with [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)
- Powered by [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- Image processing with [Pillow](https://python-pillow.org/)

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Made with ❤️ for the Computer Vision and E-commerce communities**
