# Photovoltaic-Panel-Segmentation-using-Custom-U-Net-Architecture
Solar Panels Segmentation using U-Net

This project implements a custom U-Net architecture for the semantic segmentation of solar photovoltaic (PV) panels from aerial/UAV imagery. The model is trained on high-resolution orthophotos and achieves high pixel-level accuracy, making it suitable for automated solar panel detection and mapping.

🚀 Features

Custom U-Net architecture built from scratch using TensorFlow/Keras.

Segmentation of solar panels in UAV-captured orthophotos.

Achieved 98% pixel accuracy on the test dataset.

Advanced normalization: Instance Normalization and Progressive Spatial Dropout Scheduling.

DATASET: /kaggle/input/solar-panel-detection-and-identification

Optimized training with early stopping and reduced epochs (100 → 40).

📂 Project Structure
├── solar-panels-segmentation-u-net.ipynb   # Main Jupyter Notebook
├── data/
│   ├── train/                              # Training images and masks
│   ├── val/                                # Validation images and masks
│   └── test/                               # Test set
├── models/                                 # Saved model weights
├── results/                                # Segmentation outputs and metrics
└── README.md                               # Project documentation

⚙️ Requirements

Install dependencies using:

pip install -r requirements.txt


Main libraries used:

Python 3.9+

TensorFlow / Keras

NumPy, Pandas

OpenCV, Matplotlib

scikit-learn

🖼️ Dataset

645 UAV orthophotos containing annotated solar PV panels.

High-resolution images with manually created pixel-level segmentation masks.

📊 Training & Evaluation

Loss Function: Binary Cross-Entropy + Dice Loss

Optimizer: Adam (learning rate scheduling applied)

Metrics: Pixel Accuracy, IoU, Dice Coefficient

Results:

Pixel Accuracy: 98%

Significant 50% reduction in training epochs due to normalization + dropout scheduling.

📝 How to Run

Clone this repository:

git clone https://github.com/your-username/solar-panels-segmentation-u-net.git
cd solar-panels-segmentation-u-net


Open the notebook:

jupyter notebook solar-panels-segmentation-u-net.ipynb


Train the model (requires dataset in data/ folder).

Evaluate results and visualize segmentation masks in the results/ directory.

📌 Applications

Automated detection of solar PV installations.

Renewable energy infrastructure mapping.

Urban planning and rooftop solar potential estimation.

🔮 Future Work

Extend to multi-class segmentation (e.g., rooftops, roads, vegetation).

Integrate real-time inference pipeline.

Deploy model via a web-based dashboard.

🤝 Contributing

Pull requests and suggestions are welcome. For major changes, please open an issue first to discuss your ideas.

📜 License

This project is licensed under the MIT License.
