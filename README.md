# Chess Piece Object Detector

A real-time chess piece detector built using YOLOv5 and PyTorch. This project can identify 12 different types of chess pieces (black/white rooks, knights, bishops, etc.) in images and videos.

![Detection Example](results//exp4/unnamed2.png)

---

## 🚀 Features
-   Detects 12 unique chess piece classes.
-   Trained on the Roboflow Chess Pieces public dataset.
-   Achieves a mean Average Precision (mAP) of XX.X%. *(You can find this value in the training output logs)*.
-   Built with PyTorch and the Ultralytics YOLOv5 framework.

---

## 🛠️ Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/chess-piece-detector.git](https://github.com/your-username/chess-piece-detector.git)
    cd chess-piece-detector
    ```
2.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
3.  **Install dependencies:**
    ```bash
    cd yolov5
    pip install -r requirements.txt
    ```
---

## 📖 Usage

To run inference on an image, use the `detect.py` script. The trained model weights are included in the `/weights` directory.

```bash
# Navigate to the yolov5 directory
cd yolov5

# Run detection
python detect.py --weights ../weights/best.pt --conf 0.5 --source /path/to/your/image.jpg
```