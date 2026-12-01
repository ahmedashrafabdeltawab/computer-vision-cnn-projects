# 🖼️ Computer Vision with CNNs

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-notebooks-20BEFF?logo=kaggle&logoColor=white)

**Convolutional neural networks** for image classification in medical imaging, agriculture and standard benchmarks, plus classical **OpenCV** image processing and OCR. Most notebooks were developed and run on Kaggle GPUs.

## Projects & results

Numbers are copied from each notebook's saved output (`model.evaluate` on the held-out split, or the final validation epoch when no separate evaluation was run).

### 🏥 Medical imaging

| Notebook | Dataset | Model | Reported result |
|---|---|---|---|
| [Skin-cancer detection (3D-TBP)](medical-imaging/skin-cancer-isic2024-3d-tbp.ipynb) | ISIC 2024 Challenge: 3D total-body-photo lesion crops + metadata | CNN, custom training loop | Accuracy **0.936**, precision 0.926, recall 0.947, F1 0.936, AUC 0.936 |
| [COVID-19 chest X-ray](medical-imaging/covid19-chest-xray-cnn.ipynb) | Kaggle Covid19 image dataset (COVID / viral pneumonia / normal) | CNN | Test accuracy **0.894** |

<p align="center">
  <img src="assets/covid19_samples.png" width="48%" alt="COVID-19 X-ray samples"/>
  <img src="assets/covid19_prediction_example.png" width="25%" alt="Prediction example"/>
  <img src="assets/covid19_accuracy.png" width="25%" alt="COVID-19 accuracy curve"/>
</p>

### 🌱 Agriculture

| Notebook | Dataset | Model | Reported result |
|---|---|---|---|
| [Guava disease](agriculture/guava-disease-cnn.ipynb) | Kaggle Guava Disease Dataset | CNN | Test accuracy **0.924** |
| [Vegetable classification](agriculture/vegetable-classification-cnn.ipynb) | Kaggle Vegetable Image Dataset (15 classes) | CNN | Test accuracy **0.928** |
| [Rice variety](agriculture/rice-variety-cnn.ipynb) | Kaggle Rice Image Dataset (5 varieties) | CNN | Validation accuracy **0.969** |

<p align="center">
  <img src="assets/guava_samples.png" width="38%" alt="Guava disease samples"/>
  <img src="assets/guava_accuracy.png" width="30%" alt="Guava accuracy"/>
  <img src="assets/vegetable_accuracy.png" width="30%" alt="Vegetable accuracy"/>
</p>
<p align="center"><img src="assets/rice_samples.png" width="90%" alt="Rice varieties"/></p>
<p align="center"><sub>All figures are exported from the saved notebook outputs.</sub></p>

### 📐 Benchmarks & fundamentals

| Notebook | Dataset | Model | Reported result |
|---|---|---|---|
| [MNIST digits](classic-benchmarks/mnist-dense-classifier.ipynb) | MNIST | Dense network | Training accuracy 0.967 |
| [CIFAR-10](classic-benchmarks/cifar10-cnn.ipynb) | CIFAR-10 | Small CNN (from scratch) | Validation accuracy 0.44 (baseline; see [transfer-learning repo](https://github.com/ahmedashrafabdeltawab/transformers-transfer-learning) for ResNet50 at 0.67) |
| [Gender recognition](classic-benchmarks/gender-recognition-cnn.ipynb) | Kaggle gender-recognizer face images | CNN | Accuracy ≈ 0.67 (baseline, needs augmentation / pre-trained backbone) |

### 🔧 OpenCV & OCR

| Notebook | Content |
|---|---|
| [Image-processing basics](opencv/opencv-image-processing-basics.ipynb) | Reading, color spaces, resizing, blurring, edges, contours, drawing |
| [Business-card / document scanner](opencv/business-card-scanner-ocr.ipynb) | Streamlit app: upload an image, preprocess with OpenCV and extract text with **Tesseract OCR** |

## Common pipeline

```
image folders ─► ImageDataGenerator / tf.data (rescale, augmentation) ─► Conv2D-MaxPool blocks ─► Dense head (softmax)
             ─► Adam + categorical cross-entropy ─► EarlyStopping ─► evaluate on test split ─► accuracy / loss curves
```

## Run

```bash
git clone https://github.com/ahmedashrafabdeltawab/computer-vision-cnn-projects.git
pip install -r requirements.txt
```

The easiest way to run the Kaggle notebooks is on Kaggle: attach the dataset named in the table and run all. Locally, download the dataset into `data/` (notebooks reference `../data/<folder>`).

## Related repositories

[birds-vs-drones-detection](https://github.com/ahmedashrafabdeltawab/birds-vs-drones-detection) (YOLOv8 + MobileNetV2) · [smart-vision-assistive-glasses](https://github.com/ahmedashrafabdeltawab/smart-vision-assistive-glasses) (YOLO banknote detection)

## Author

**Ahmed Ashraf AbdelTawab**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/ahmed-ashraf-aa00b5304) · [Kaggle](https://www.kaggle.com/ahmedashraf299)

MIT License.
