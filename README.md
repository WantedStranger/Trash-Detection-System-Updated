# ♻ Waste Classification System 🌱

A **Streamlit web app** that classifies waste into the correct dustbin using a trained deep learning model.  
This project helps promote waste segregation by identifying the type of waste (plastic, glass, paper, etc.) and suggesting the correct bin.

---

## 🚀 Features
- Upload an image of waste and get **real-time classification**.
- Shows the **correct bin image, name, and description**.
- Displays **Top-3 predictions** with confidence scores.
- Visual **confidence bar chart** for all classes.
- Interactive **Explore All Bins** section with images, examples, and descriptions.
- Highlights the **predicted bin** with a gold border.

---

## 🗂 Classes Supported
The model classifies images into **6 categories**:

| Class      | Bin Type                        | Color  |
|------------|---------------------------------|--------|
| Cardboard  | Green Bin (Paper & Cardboard)   | Green  |
| Paper      | Green Bin (Paper & Cardboard)   | Green  |
| Glass      | Yellow Bin (Glass Waste)        | Yellow |
| Plastic    | Blue Bin (Recyclables)          | Blue   |
| Metal      | Blue Bin (Recyclables)          | Blue   |
| Trash      | Red Bin (Other Waste)           | Red    |

---

## 📂 Project Structure

WasteProject/
│
├── app.py # Main Streamlit app
├── waste_classifier_model.h5 # Trained Keras model
├── bins/ # Dustbin images
│ ├── green_bin.png
│ ├── yellow_bin.png
│ ├── blue_bin.png
│ └── red_bin.png
└── README.md # Project documentation

## ⚙️ Installation

1. Clone this repository or copy project files:
   ```bash
   git clone https://github.com/your-username/WasteClassifier.git
   cd WasteClassifier
Install required dependencies:

bash
Copy code
pip install -r requirements.txt
Example requirements.txt:

txt
Copy code
streamlit
tensorflow
pillow
matplotlib
pandas
numpy
Place your trained model file as:

bash
Copy code
WasteProject/waste_classifier_model.h5
Place your bin images inside the bins/ folder.

▶️ Running the App
Run the following command inside the project folder:

bash
Copy code
streamlit run app.py
This will open the app in your browser (default: http://localhost:8501).

🖼 Screenshots
Upload & Prediction
Upload an image and see the predicted bin with confidence.

Explore All Bins
View all bins with images, examples, and descriptions.

✨ Future Improvements
Add mobile-friendly UI.

Extend to more waste categories.

Deploy online with Streamlit Cloud / Hugging Face / Heroku.

📝 License
This project is open-source. You can modify and use it for educational or research purposes.
