# Pix2Pix Implementation

This repository contains an implementation of the **Pix2Pix** model using TensorFlow.  
Pix2Pix is a conditional Generative Adversarial Network (cGAN) for image-to-image translation tasks.

## Project Structure
- `pix2pix.ipynb` — Jupyter Notebook containing the Pix2Pix model, training loop, and visualization.
- `requirements.txt` — List of Python dependencies to run the notebook.
- `.gitignore` — To ignore unnecessary files such as virtual environments, logs, and checkpoints.
- `logs/` — TensorBoard logs (ignored in git).
- `training_checkpoints/` — Saved training checkpoints (ignored in git).
- `venv/` — Local virtual environment (ignored in git).

## Setup Instructions

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>

2. Create and activate a virtual environment:
    ```bash
    python -m venv venv
    source venv/bin/activate   # On Linux/Mac
    venv\Scripts\activate      # On Windows

3. Install dependencies:
    ```bash
    pip install -r requirements.txt

4. Launch Jupyter Notebook:
    ```bash
    jupyter notebook

## Usage

2. Open `pix2pix.ipynb` and run the cells.

---

## Dataset

The notebook is designed to work with datasets in the **Pix2Pix** format (e.g., maps, facades).  
You can download sample datasets from the [Pix2Pix official page](http://efrosgans.eecs.berkeley.edu/pix2pix/datasets/).

Place your dataset in a suitable folder and update the dataset path inside the notebook.

---

## Training

- Training progress and images are logged in the `logs/` directory (TensorBoard).
- Model weights are saved in the `training_checkpoints/` directory.

---

## Results

After training, the notebook demonstrates **input → generated → target** image comparisons.

---

## References

- [Pix2Pix Paper](https://arxiv.org/abs/1611.07004) by Isola et al.
- [TensorFlow Pix2Pix Tutorial](https://www.tensorflow.org/tutorials/generative/pix2pix)
3e

