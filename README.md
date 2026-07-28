# GeoVision

GeoVision is a computer vision project designed to predict where a photo was taken on a university campus and the angle of the camera. The project uses deep learning models to analyze images and understand their location and orientation.

## Project Structure

The project is organized into three main Jupyter Notebooks:

*   **Region Predictor**: This notebook trains a model to look at an image and classify it into one of 15 specific campus areas, such as the Main Gate or Research Street.
*   **Angle Predictor**: This notebook focuses on estimating the camera angle from which the photo was taken. 
*   **Campus Prediction**: This notebook handles the preparation of the dataset. It cleans the data and sets up the images so they are ready for the models to learn from.

## Dataset

The models learn from a large dataset of campus photos. The images cover various locations, lighting conditions, and perspectives. 

Here is a look at some sample images from our training data. You can see the variety of scenes the model needs to understand:

![Campus Image Samples](images/region-predictor_img_0.png)
*Sample images from the dataset, showing different areas of the campus.*

Before we train the models, it is important to know how much data we have for each location. We created a chart to see the distribution of images across the different regions. This helps us see if certain areas have more photos than others.

![Data Distribution](images/region-predictor_img_1.png)
*A bar chart showing the number of images available for each campus region.*

## Training the Models

We use PyTorch to build and train our models. By using pre-trained networks (like ResNet and ConvNeXt), the models can learn faster and more accurately. The notebooks contain all the code needed to load the images in batches, pass them through the neural network, and adjust the model based on its mistakes.

We track the performance of the models by plotting their accuracy and error rates over time. This allows us to see how well the model is learning and when it is ready to be used.

![Model Performance](images/region-predictor_img_2.png)
*A graph tracking the performance metrics during the training process.*

## Setup

To run this project on your own machine:
1. Install the required libraries, such as PyTorch, OpenCV, Pandas, and Matplotlib.
2. Update the file paths in the notebooks to point to your local copy of the dataset.
3. Open the Jupyter Notebooks and run the cells to prepare the data and train the models.
