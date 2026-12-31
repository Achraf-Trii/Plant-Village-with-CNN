# PlantVillage CNN — Plant Disease Classification

A deep-learning project using a Convolutional Neural Network (CNN) to classify plant
leaf images from the PlantVillage dataset.

## Project contents

- `plantvillage_CNN.ipynb` — notebook containing data loading, preprocessing,
  augmentation, CNN construction, training, evaluation, and sample predictions.
- `requirements.txt` — Python dependencies.
- `LICENSE` — MIT License.

## Dataset

The notebook expects the dataset directory to be named `PlantVillage` and to be
available in the working directory.

Dataset source:
https://www.kaggle.com/datasets/arjuntejaswi/plant-village

Download the dataset from Kaggle, extract it, and arrange the folders so that
`PlantVillage` contains one subfolder per class.

**Note:** The dataset is not included in this repository.

## Run locally

1. Clone the repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd <YOUR_REPOSITORY_FOLDER>
   ```

2. Create and activate a virtual environment (recommended).

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Place the extracted dataset in the project directory as `PlantVillage/`.

5. Start Jupyter:

   ```bash
   jupyter notebook plantvillage_CNN.ipynb
   ```

## Main workflow

1. Load and inspect the PlantVillage image dataset.
2. Split the data into training, validation, and test sets.
3. Cache, shuffle, and prefetch the datasets.
4. Resize and rescale images; apply data augmentation.
5. Build and train a CNN.
6. Evaluate the model and visualize accuracy/loss curves.
7. Test predictions on sample images.

## Technologies

- Python
- TensorFlow / Keras
- CNN (Convolutional Neural Network)
- NumPy
- Matplotlib
- Jupyter Notebook

## Author

Achraf Trii

## License

This project is licensed under the MIT License. See `LICENSE` for details.
