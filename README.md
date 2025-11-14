AI Fruit Quality Detection System

This project uses YOLOv8 to detect fruits in an image and a TensorFlow/Keras model to classify the quality of each detected fruit as GOOD, NORMAL, or BAD.
The app runs using Streamlit, and users can test it with their laptop/PC camera.
---------------------------------------------------------------------------------------
🔧 Requirements

Make sure the following files are in the same folder:
app.py
quality_model.keras
yolov8n.pt
class_names.txt
requirements.txt

You must have Python 3.9 or above installed.
----------------------------------------------------------------------------------------
🚀 How to Run the App

Open Terminal / CMD inside the project folder.

# (Optional) Create a virtual environment:
python -m venv venv

# Activate it:
Windows: venv\Scripts\activate
Mac/Linux: source venv/bin/activate

# Install required packages:
pip install -r requirements.txt

# Run the Streamlit app:
streamlit run app.py

A browser window will open automatically.
--------------------------------------------------------------------------------------
Allow camera permissions, click Take Picture, and the app will:
Detect fruits
Predict their quality
Show confidence & shelf-life information
