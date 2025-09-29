# Final-Project
1.Digital Regoconization
2.Mood-based-Recommendation system
3.Warhouse-Products

1.Digital Regoconization
Problem Statement:
Design a CNN-based image classification system to recognize hand signs representing digits (0–9) from grayscale images to enable real-time communication for hearing-impaired users.
dataset:
The dataset contains grayscale 28x28 pixel images representing hand gestures for digits 0 to 9. Preprocessing includes normalization (0–1), reshaping, and optional augmentations like rotation or shifting.
Metrics:
Precision,F1 Score,Recall and Accuracy


2.Mood-based-Recommendation system
Problem Statement:
Design a machine learning model that classifies a user’s mood based on physiological signals such as heart rate, skin temperature, and eye-blink rate. Once classified, recommend a suitable music genre (e.g., Happy → Pop, Stressed → Lo-fi) to enhance the user’s emotional state.
dataset:
The dataset simulates real-world physiological patterns associated with different moods:
● Heart Rate increases under stress, decreases during relaxation.
● Blink Rate varies with mood intensity and focus.
● Time of Day is included as a contextual feature.
● Preprocessing Steps Required:
○ Handle null values and outliers
○ Convert categorical variables using one-hot encoding
○ Normalize continuous features if needed
Metrics;
● A trained classification model with high accuracy (>80%) on mood prediction.
● A complete end-to-end system that takes raw inputs and recommends music genres.
● Visualizations showing decision boundaries or model behavior.
● A clear mapping of moods to music.


3.Warhouse-Products
Problem Statement:
Modern warehouses face significant challenges in managing large volumes of diverse inventory. Products vary widely in size, shape, and demand frequency, often leading to inefficient space usage and increased retrieval times. Traditional storage systems do not dynamically adapt to these variations, causing bottlenecks in operations and delays in order fulfillment.
dataset:
• Generated with realistic warehouse product stats
• Includes nulls and outliers to simulate messy industrial data
• Categorical feature (Product Category) can be used to validate clusters
• Requires preprocessing and dimensionality reduction before clustering
