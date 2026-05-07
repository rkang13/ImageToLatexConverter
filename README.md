# Image to LaTeX Converter

A machine learning course project that converts images of mathematical equations into formatted LaTeX code.

## Repository Contents

- **`Project.ipynb`**: The main Jupyter Notebook containing data preprocessing, model training, and evaluation code.
- **`datasets/`**: Contains the data used for the project, including:
  - **CROHME Dataset files**: Images and labels (`crohme_images.zip`, `crohme_labels.csv`, etc.)
  - **MathWriting Dataset files**: Images and labels (`mathwriting_images.zip`, `mathwriting_labels.csv`, etc.)
  - **`vocab.txt`**: The vocabulary file used for tokenizing LaTeX strings.

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/rkang13/ImageToLatexConverter.git
   cd ImageToLatexConverter
   ```
2. Unzip the image files in the `datasets/` folder if necessary.
3. Open `Project.ipynb` using Jupyter Notebook or Jupyter Lab.
4. Run the cells sequentially to see the data processing pipeline and model results.
