# fashion-recommendation-system
AI-powered Fashion Recommendation System that suggests personalized outfits and clothing items based on user preferences, trends, and style patterns. Built using Machine Learning and TensorFlow to deliver smart, accurate, and user-friendly fashion recommendations.

# Project Description
The Fashion Recommendation System uses Deep Learning models such as ResNet50 for feature extraction and Nearest Neighbors Algorithm for similarity matching. The application analyzes visual features of uploaded clothing images and recommends similar fashion items from the dataset.

This project demonstrates the practical implementation of:

Machine Learning
Deep Learning
Computer Vision
Recommendation Systems
Streamlit Web Applications

The system is designed with a modern user interface and includes user authentication, recommendation history, and image-based similarity search.

# Technology Stack & Tools Used
# Programming Language
1. Python – Used as the core programming language for developing the recommendation system and implementing machine learning functionalities.
# Frameworks & Libraries
1.Streamlit – Used to create the interactive web application and user interface.
2.TensorFlow – Used for deep learning operations and model support.
3.PyTorch – Used for implementing the ResNet50 deep learning model and feature extraction.
4.Scikit-learn – Used for similarity matching and machine learning algorithms like Nearest Neighbors.
5.NumPy – Used for numerical computations and vector operations.
6.Pandas – Used for dataset handling and data preprocessing.
7.PIL (Pillow) – Used for image loading and image processing tasks.
8.Deep Learning Model
9.ResNet50 (Pre-trained CNN Model) – Used for extracting deep visual features from fashion images.
Database
10.SQLite – Used for storing user login information and recommendation history.
#Tools & Platforms
1. VS Code – Used as the development environment for coding and debugging.
2. Git & GitHub – Used for version control, project management, and code hosting.

# Features & Functionalities Implemented
 1. User Authentication System
    Allows users to create accounts and securely log in to the application using password hashing for better security.
 2. Image Upload System
    Users can upload fashion or clothing images in JPG, PNG, and JPEG formats for recommendations.
 3. Deep Learning Based Recommendation
    Uses the ResNet50 deep learning model to extract visual features and generate image embeddings for similarity analysis.
 4. Fashion Recommendation Engine
    Recommends visually similar clothing products using the Nearest Neighbors similarity search algorithm.
 5. Recommendation History
    Stores previous user searches and displays past recommendation results for easy access.
6.  Modern User Interface
    Provides an interactive and responsive Streamlit-based interface with a modern dark theme design.
7.  Fast Processing
    Generates recommendations quickly using efficient feature extraction and similarity matching techniques.

# Working of the System
  User uploads a clothing image.
  The image is processed using the ResNet50 model.
  Deep features are extracted from the image.
  Feature vectors are compared with stored embeddings.
  Nearest similar fashion items are identified.
  Recommended products are displayed to the user.

#Installation & Execution Steps
 Step 1: Clone the Repository
  git clone https://github.com/DarshanBhawsarDS/fashion-recommendation-system.git
 Step 2: Open Project Folder
  cd fashion-recommendation-system
 Step 3: Install Required Libraries
  pip install -r requirements.txt
 Step 4: Generate Image Embeddings
  python build.py
 Step 5: Run the Application
  streamlit run app.py
 Step 6: Open in Browser
  The application will automatically open in your browser at:
  http://localhost:8501

# Project Screenshots / Output
 1. Home Page
    User authentication interface
    Modern luxury UI design
    <img width="1116" height="874" alt="Screenshot 2026-04-29 200220" src="https://github.com/user-attachments/assets/ccca149a-2f6e-4228-a0f1-a8a329a256ef" />
 2. Upload Section
    Upload clothing image
    <img width="1792" height="755" alt="Screenshot 2026-04-29 200324" src="https://github.com/user-attachments/assets/472143e2-758a-45bb-9e37-1d9b324a66a7" />
3. Recommendation Results
   Displays visually similar fashion products
   <img width="1806" height="681" alt="Screenshot 2026-04-29 200539" src="https://github.com/user- attachments/assets/130a032c-a25b-4a43-80be-fb78b28a413c" />

    
