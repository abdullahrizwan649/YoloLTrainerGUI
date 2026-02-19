# Application Structure

```
┌─────────────────────────────────────────────────────────────────┐
│         YOLO Live Trainer & Infer Pro + Image Resizer           │
│                     (CustomTkinter Window)                       │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
        ┌──────────────────────────────────────────┐
        │          CTkTabview (3 Tabs)             │
        └──────────────────────────────────────────┘
                 │        │          │
    ┌────────────┼────────┼──────────┼────────────┐
    │            │        │          │            │
    ▼            ▼        ▼          ▼            ▼
┌────────┐  ┌────────┐  ┌─────────────────────┐
│ Train  │  │ Infer  │  │  Resize (NEW!)      │
└────────┘  └────────┘  └─────────────────────┘


═══════════════════════════════════════════════════════════════
                        TRAIN TAB
═══════════════════════════════════════════════════════════════

┌─────────────────────────────┐  ┌────────────────────────────┐
│   Configuration Panel       │  │    Status Panel            │
│   (380px width)             │  │    (Flexible width)        │
├─────────────────────────────┤  ├────────────────────────────┤
│ • Dataset YAML              │  │ Control Bar:               │
│ • Model Selection           │  │  [Start] [Stop] [Results]  │
│ • Epochs                    │  │                            │
│ • Batch Size                │  │ Live Dashboard:            │
│ • Image Size                │  │  Status | Epoch | Progress │
│ • Project/Experiment        │  │  Time | ETR | Speed        │
│ • Device (CPU/GPU)          │  │  mAP@.50 | mAP@.5-.95     │
│ • Resume Training           │  │                            │
│                             │  │ Training Plots:            │
│ ─────────────────           │  │  📊 Loss Components        │
│                             │  │  📊 Validation mAP         │
│ System Status:              │  │                            │
│  CPU: ▓▓▓░░ 60%            │  │ Console Output:            │
│  RAM: ▓▓▓▓░ 80%            │  │  Training logs...          │
│  GPU: ▓▓░░░ 40%            │  │  Epoch 1/100...            │
│                             │  │  Loss: 0.05...             │
│ Theme: [Dark/Light]         │  │                            │
└─────────────────────────────┘  └────────────────────────────┘


═══════════════════════════════════════════════════════════════
                        INFER TAB
═══════════════════════════════════════════════════════════════

┌─────────────────────────────┐  ┌────────────────────────────┐
│   Configuration Panel       │  │    Output Panel            │
│   (380px width)             │  │    (Flexible width)        │
├─────────────────────────────┤  ├────────────────────────────┤
│ • Model Selection (.pt)     │  │ Inference Output:          │
│ • Source (Image/Video)      │  │                            │
│ • Device                    │  │  ┌──────────────────────┐  │
│                             │  │  │                      │  │
│ Parameters:                 │  │  │   Detection Result   │  │
│  Confidence: ──●────── 0.25 │  │  │                      │  │
│  IoU:        ────●──── 0.45 │  │  │   (Live Preview)     │  │
│                             │  │  │                      │  │
│ • Project Name              │  │  └──────────────────────┘  │
│ • Output Name               │  │                            │
│                             │  │  Progress: ▓▓▓▓▓░░░░░ 50% │
│ [Run Inference]             │  │                            │
│ [Stop] [Open Output]        │  │ Inference Console:         │
│                             │  │  Processing frame 1/100... │
│ Status: Idle                │  │  Objects detected: 3       │
└─────────────────────────────┘  └────────────────────────────┘


═══════════════════════════════════════════════════════════════
                     RESIZE TAB (NEW!)
═══════════════════════════════════════════════════════════════

┌─────────────────────────────┐  ┌────────────────────────────┐
│   Configuration Panel       │  │    Preview Panel           │
│   (400px width)             │  │    (Flexible width)        │
├─────────────────────────────┤  ├────────────────────────────┤
│ Input Source:               │  │ Image Preview:             │
│  Single Image: [Browse]     │  │                            │
│  Batch Folder: [Browse]     │  │  ┌──────────────────────┐  │
│  📸 20 images selected      │  │  │                      │  │
│                             │  │  │   Original Image     │  │
│ ─────────────────           │  │  │    1920x1080         │  │
│                             │  │  │   product_01.jpg     │  │
│ Resize Method:              │  │  │                      │  │
│  ⚪ Fixed Size              │  │  │   [Preview Here]     │  │
│  🔘 Maintain Aspect Ratio   │  │  │                      │  │
│  ⚪ Scale by Percentage     │  │  └──────────────────────┘  │
│  ⚪ Smart Crop              │  │                            │
│                             │  │  Navigation:               │
│ ─────────────────           │  │   [◀ Previous] 1/20 [▶]   │
│                             │  │                            │
│ Dimensions:                 │  │ ─────────────────          │
│  Width:  [640    ]          │  │                            │
│  Height: [640    ]          │  │ Resize Console:            │
│  Quality: [95     ] (1-100) │  │  ┌──────────────────────┐  │
│                             │  │  │ Processing [1/20]:   │  │
│ Padding Color:              │  │  │ ✓ product_01.jpg     │  │
│  [White ▼]                  │  │  │ ✓ product_02.jpg     │  │
│                             │  │  │ Processing [3/20]:   │  │
│ ─────────────────           │  │  │ ...                  │  │
│                             │  │  └──────────────────────┘  │
│ Output Settings:            │  │                            │
│  Output Folder: [Browse]    │  │                            │
│  Format: [Same as input ▼]  │  │                            │
│  Prefix: [resized_      ]   │  │                            │
│                             │  │                            │
│ [Start Resize] [Stop]       │  │                            │
│ [Open Output]               │  │                            │
│                             │  │                            │
│ Progress: ▓▓▓▓▓▓░░░░ 60%   │  │                            │
│ Status: Resizing...         │  │                            │
└─────────────────────────────┘  └────────────────────────────┘


═══════════════════════════════════════════════════════════════
                    THREAD ARCHITECTURE
═══════════════════════════════════════════════════════════════

Main Thread (GUI)
    │
    ├─→ Training Thread ──→ YOLO CLI Process
    │       │
    │       └─→ log_queue → Main Thread
    │
    ├─→ Inference Thread ──→ YOLO CLI Process  
    │       │
    │       └─→ infer_log_queue → Main Thread
    │
    ├─→ Resize Thread ──→ PIL Image Processing
    │       │
    │       └─→ resize_log_queue → Main Thread
    │
    └─→ System Monitor Thread
            │
            └─→ system_stats → Main Thread


═══════════════════════════════════════════════════════════════
                    DATA FLOW - RESIZE
═══════════════════════════════════════════════════════════════

User Input
    │
    ├─→ Browse Images → resize_source_images[]
    ├─→ Select Method → resize_method_var
    ├─→ Set Dimensions → width, height, percentage
    ├─→ Choose Output → resize_output_folder
    │
    ▼
[Start Resize] Button Clicked
    │
    ▼
_start_resize()
    │
    ├─→ Validate inputs
    ├─→ Create resize_params dict
    ├─→ Start resize_thread
    │
    ▼
_run_resize_process(params)
    │
    ├─→ Loop through images
    │   │
    │   ├─→ Load image (PIL)
    │   ├─→ Apply resize method
    │   │   │
    │   │   ├─→ Fixed Size
    │   │   ├─→ Aspect Ratio + Padding
    │   │   ├─→ Percentage Scale
    │   │   └─→ Smart Crop
    │   │
    │   ├─→ Convert format if needed
    │   ├─→ Save to output folder
    │   │
    │   └─→ Send to queue:
    │       ├─→ ("log", message)
    │       └─→ ("progress", 0.5)
    │
    ▼
resize_log_queue
    │
    ▼
_process_resize_queue() [Main Thread]
    │
    ├─→ Update console_log
    ├─→ Update progress_bar
    └─→ Update status on complete


═══════════════════════════════════════════════════════════════
                    RESIZE METHODS DETAIL
═══════════════════════════════════════════════════════════════

1. FIXED SIZE
   Input: 1920x1080 → Output: 800x800
   ┌──────────────┐      ┌─────────┐
   │              │      │  ████   │
   │   Original   │  →   │  ████   │
   │              │      │  ████   │
   └──────────────┘      └─────────┘
   (May distort)

2. MAINTAIN ASPECT RATIO
   Input: 1920x1080 → Output: 800x800 (with padding)
   ┌──────────────┐      ┌─────────┐
   │              │      │░░░░░░░░░│
   │   Original   │  →   │░▓▓▓▓▓▓▓░│
   │              │      │░░░░░░░░░│
   └──────────────┘      └─────────┘
   (Centered, no distortion)

3. SCALE BY PERCENTAGE
   Input: 2000x1500 @ 50% → Output: 1000x750
   ┌──────────────┐      ┌─────────┐
   │              │      │         │
   │   Original   │  →   │ Scaled  │
   │              │      │         │
   └──────────────┘      └─────────┘
   (Proportional)

4. SMART CROP
   Input: 1920x1080 → Output: 800x800
   ┌──────────────┐      ┌─────────┐
   │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│      │  ████   │
   │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│  →   │  ████   │
   │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│      │  ████   │
   └──────────────┘      └─────────┘
   (Crops sides, keeps center)


═══════════════════════════════════════════════════════════════
                    FILE STRUCTURE
═══════════════════════════════════════════════════════════════

YoloLTrainerGUI/
│
├── main.py                    # Main application (2000+ lines)
│   ├── YoloTrainerApp class
│   ├── Train tab methods
│   ├── Infer tab methods
│   └── Resize tab methods (NEW!)
│
├── requirements.txt           # Python dependencies
│
├── README.md                  # Project overview
├── QUICK_START.md            # 5-min tutorial (NEW!)
├── RESIZE_GUIDE.md           # Complete guide (NEW!)
└── IMPLEMENTATION_SUMMARY.md  # Technical docs (NEW!)


═══════════════════════════════════════════════════════════════
                    STATE MANAGEMENT
═══════════════════════════════════════════════════════════════

Training State:
    self.is_training           : bool
    self.training_thread       : Thread
    self.training_process      : subprocess.Popen
    self.log_queue             : Queue
    self.stop_event            : Event
    self.current_epoch         : int
    self.metrics_data          : dict

Inference State:
    self.is_inferring          : bool
    self.inference_thread      : Thread
    self.inference_process     : subprocess.Popen
    self.infer_log_queue       : Queue
    self.infer_stop_event      : Event
    self.infer_source_type     : str

Resize State (NEW!):
    self.is_resizing                 : bool
    self.resize_thread               : Thread
    self.resize_log_queue            : Queue
    self.resize_stop_event           : Event
    self.resize_source_images        : list
    self.current_resize_preview_index: int
    self.resize_output_folder        : str

System State (Shared):
    self.gpu_monitor_thread    : Thread
    self.system_stats          : dict
    self.appearance_mode_tracker: StringVar


═══════════════════════════════════════════════════════════════
                    TYPICAL USE CASE
═══════════════════════════════════════════════════════════════

1. E-commerce Product Photography Workflow:

   Step 1: Capture Photos
      📷 Take 50 product photos
      📁 Save to folder: raw_products/

   Step 2: Batch Resize (NEW!)
      📂 Open app → Resize tab
      📁 Select folder: raw_products/
      ⚙️  Method: Maintain Aspect Ratio
      📏 Dimensions: 1200x1200
      🎨 Padding: White
      💾 Output: resized_products/
      ▶️  Start Resize → Done in ~30 seconds!

   Step 3: Train YOLO (Optional)
      📂 Switch to Train tab
      📄 Select dataset.yaml
      🤖 Choose yolov8m.pt
      📊 Set epochs: 100
      ▶️  Start Training

   Step 4: Run Inference
      📂 Switch to Infer tab
      🤖 Select trained best.pt
      📁 Select product image
      🔍 Adjust confidence: 0.5
      ▶️  Run Inference
      👁️  View detections!

Result: Professional e-commerce workflow in one app!


═══════════════════════════════════════════════════════════════
                    SUMMARY
═══════════════════════════════════════════════════════════════

✅ 3 Tabs: Train, Infer, Resize
✅ All tabs fully integrated
✅ Thread-safe operations
✅ Real-time feedback
✅ Professional UI
✅ Comprehensive documentation
✅ Ready for production

Total Features: 40+
Total Lines: 2400+
Total Documentation: 1000+ lines
Ready to use: YES ✓
```
