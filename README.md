# Wildlife-Count-AI
Wildlife Counts AI is an AI-powered image classification system that identifies wildlife categories from uploaded photographs using Google Teachable Machine to support wildlife conservation awareness.
# 🐘 Wildlife Counts AI

### AI-Powered Wildlife Image Classification System

## 📌 Project Overview

Wildlife Counts AI is an AI-powered wildlife image classification system developed using **Google Teachable Machine**. It classifies uploaded wildlife photographs into predefined categories using machine learning.

The project aims to support wildlife conservation awareness by demonstrating how artificial intelligence can be used to classify wildlife images.

## 🎯 Objectives

- Develop an AI-based wildlife image classification system.
- Classify uploaded photographs into predefined wildlife categories.
- Use Google Teachable Machine to train an image classification model.
- Display the predicted category and confidence score.
- Create a simple, user-friendly web interface.
- Promote awareness of artificial intelligence in wildlife conservation.

## 🐾 Classification Categories

The model is designed with eight classes:

1. **Elephant** – Asian elephant images.
2. **Deer** – Spotted deer (Chital) images.
3. **Tiger** – Bengal tiger images.
4. **Leopard** – Indian leopard images.
5. **Wild_Boar** – Indian wild boar images.
6. **No_Animal** – Wildlife environments without visible animals.
7. **Mixed_Wildlife** – Images containing multiple animals or species.
8. **Other_Unknown** – Other animals or unrelated images.

## 🛠️ Technologies Used

- **Google Teachable Machine** – Image model training.
- **HTML5** – Web page structure.
- **CSS3** – Styling and responsive design.
- **JavaScript** – Application functionality and model integration.
- **TensorFlow.js** – Running the trained model in the browser.
- **Visual Studio Code** – Development environment.

## ⚙️ How It Works

1. Collect and organise wildlife images into eight categories.
2. Upload the training images to Google Teachable Machine.
3. Train an image classification model.
4. Export the trained model for browser use.
5. Integrate the model into the website using JavaScript.
6. Upload a wildlife photograph through the website.
7. The model predicts the most likely category.
8. Display the predicted category and confidence score.

## 📂 Project Structure

```text
Wildlife_Counts_AI/
│
├── Dataset/
│   ├── Elephant/
│   ├── Deer/
│   ├── Tiger/
│   ├── Leopard/
│   ├── Wild_Boar/
│   ├── No_Animal/
│   ├── Mixed_Wildlife/
│   └── Other_Unknown/
│
├── index.html
├── style.css
├── README.md
└── Model/
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Ensure that `index.html` and `style.css` are in the same folder.
4. Install the Live Server extension if required.
5. Right-click `index.html`.
6. Select **Open with Live Server**.
7. Wait for the Teachable Machine model to load.
8. Upload a wildlife photograph.
9. Click the Analyze button to view the prediction.

**Note:** An active internet connection is required to load the hosted model and JavaScript libraries.

## 🔗 Trained Teachable Machine Model

[Open Wildlife Counts AI Model](https://teachablemachine.withgoogle.com/models/YvIn4w6Lp/)

## 🌱 Applications

- Wildlife conservation awareness.
- Educational demonstrations of machine learning.
- Basic wildlife image classification.
- Introduction to AI applications in environmental monitoring.

## ⚠️ Limitations

- The system classifies the entire uploaded photograph into one predicted category.
- It does not detect individual animals or draw bounding boxes.
- It does not count individual animals in an image.
- Mixed Wildlife identifies a mixed scene but does not separately identify every species.
- Prediction confidence does not necessarily represent real-world accuracy.

## 🔮 Future Enhancements

- Expand the dataset with more wildlife species.
- Improve model performance using a larger and more diverse dataset.
- Develop a wildlife image classification history feature.
- Add an admin dashboard for viewing classification records.
- Explore individual animal detection and counting as a separate future enhancement.

## 👩‍💻 Project Information

**Project Name:** Wildlife Counts AI  
**Domain:** Artificial Intelligence and Machine Learning  
**Technique:** Image Classification  
**Training Platform:** Google Teachable Machine  
**Project Type:** MCA Academic Project

---

*Developed as an academic project to explore the applications of Artificial Intelligence in wildlife conservation.*
