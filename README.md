# 🌶️ ChilliNexis – An Integrated Deep Learning System for Chilli Plant Disease Detection and Agricultural Decision Support

**ChilliNexis** is an AI-powered agricultural support system designed to help identify chilli plant diseases and provide useful crop-care insights. It uses deep learning and a web-based interface to analyze chilli leaf images, estimate disease severity, and provide organic treatment recommendations.

The platform also includes market price insights, plant health prognosis, and optional SMS alerts to support informed agricultural decision-making.

## 🚀 Key Features

### 🌿 1. Chilli Disease Detection

- Deep learning-based disease classification using **MobileNetV2 Transfer Learning**.
- Upload chilli leaf images for automated analysis.
- Supports five classification categories:
  - Chilli Whitefly
  - Chilli Yellowish
  - Chilli Anthacnose
  - Chilli Leaf Curl Virus
  - Chilli Healthy

### 🩺 2. Disease and Health Analysis

- Displays the predicted disease and model confidence.
- Provides disease severity information.
- Presents symptoms and relevant disease details.
- Helps users understand the condition of their chilli plants.

### 🌱 3. Organic Treatment Recommendations

- Provides organic treatment suggestions for detected diseases.
- Includes preventive care recommendations.
- Supports more informed and sustainable crop management.

### 📊 4. Plant Health Prognosis

- Provides plant health and prognosis insights.
- Helps users understand the condition of their chilli plants.

### 💹 5. Market Price Prediction

- Provides chilli market price insights using agricultural market data.
- Includes market-related analysis to support better selling decisions.

### 📩 6. SMS Alert System

- Integrates SMS notifications using the Fast2SMS API.
- Supports disease alert notifications with prediction information.
- SMS functionality can be enabled or disabled through environment configuration.
- Restricted to an authorized demonstration number when enabled.

### 🤖 7. AI Assistant

- Includes an AI assistant interface for agricultural queries.

### 📱 8. User-Friendly Web Interface

- Responsive web-based application.
- Image upload and analysis interface.
- Dedicated pages for diseases, analytics, market prices, and project information.

## 🛠️ Technology Stack

| Category             | Technologies          |
| -------------------- | --------------------- |
| Programming Language | Python                |
| Backend              | Flask                 |
| Frontend             | HTML, CSS, JavaScript |
| Deep Learning        | TensorFlow, Keras     |
| Transfer Learning    | MobileNetV2           |
| Image Processing     | Pillow, NumPy         |
| Database             | MongoDB               |
| AI Integration       | Google Gemini API     |
| SMS Integration      | Fast2SMS API          |
| Deployment           | Render                |
| Version Control      | Git, GitHub           |

## 🧠 Deep Learning Model

ChilliNexis uses **MobileNetV2**, a convolutional neural network architecture based on transfer learning.

The model is adapted for chilli leaf disease classification through:

- Image preprocessing and resizing.
- Transfer learning using pretrained MobileNetV2 weights.
- Model training and fine-tuning.
- Multi-class disease prediction.

The model accepts chilli leaf images and predicts one of the five supported categories.

## 📂 Project Structure

```text
ChilliNexis/
│
├── app.py
├── requirements.txt
├── Procfile
├── README.md
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── about.html
│   ├── diseases.html
│   ├── assistant.html
│   └── contact.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── data/
│   └── Indian mandi market datasets
│
└── models/
    └── Trained model files (configured separately)
```

*Note: This is a representative project structure. Model files and other large assets may be excluded from the Git repository and need to be configured separately.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/pvarshitha28/ChilliNexis.git
cd ChilliNexis
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

Example:

```env
SECRET_KEY=your_secret_key
MONGO_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key

ENABLE_SMS=false
FAST2SMS_API_KEY=your_fast2sms_api_key
DEMO_SMS_PHONE=your_authorized_demo_number
```

Configure only the integrations you intend to use. Keep API keys, database credentials, and other secrets private. Never commit the `.env` file.

For public deployment, keep SMS disabled unless a properly authorized setup is required.

### 5. Run the Application

```bash
python app.py
```

## 🔐 Security

- Sensitive configuration is managed through environment variables.
- `.env` files are excluded from version control.
- SMS functionality is controlled through an environment setting.
- When SMS is enabled, the backend restricts recipients to the configured demonstration number.

## ☁️ Deployment

The application is configured for deployment using Render.

General deployment requirements:

- Connect the GitHub repository to Render.
- Install dependencies from `requirements.txt`.
- Configure the required environment variables in Render.
- Configure the appropriate model and dataset assets.
- Keep public SMS functionality disabled unless explicitly authorized.

## 🎯 Project Objectives

- Automate chilli plant disease identification using deep learning.
- Provide accessible plant health and severity information.
- Recommend organic disease management practices.
- Provide chilli market price insights.
- Develop an integrated agricultural support platform.

## 🔮 Future Enhancements

- Expand the disease dataset for improved generalization.
- Improve prediction accuracy across different environmental conditions.
- Add regional agricultural market data.
- Enhance crop health monitoring and analytics.
- Extend multilingual support for farmers.

## 📚 Dataset

The chilli disease classification model uses a preprocessed chilli disease image dataset.

**Dataset source:** Kaggle

[Preprocessed Chilli Disease Dataset – Kaggle](https://www.kaggle.com/datasets/ravindubandara3002/preprocessed-chilli-disease-dataset)

Please refer to the original dataset page for its description, usage conditions, and attribution requirements.
