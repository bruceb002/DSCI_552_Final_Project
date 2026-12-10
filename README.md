# DSCI 552 Final Project

## Environment Setup

This project was developed and executed using Python 3.11 in a dedicated Conda environment on an Apple Silicon M1 Mac with TensorFlow Metal GPU acceleration.

To reproduce the Python environment, run the following commands from the project root:

```bash
conda create -n dsci552-final python=3.11 -y
conda activate dsci552-final
pip install -r requirements.txt
pip install ipykernel
```

Register the environment as a Jupyter kernel:

```bash
python -m ipykernel install --user --name dsci552-final --display-name "Python (DSCI 552 Final)"
```

Open the notebook and select **Python (DSCI 552 Final)** as the kernel.

TensorFlow Metal is conditionally installed on Apple Silicon Macs. Other supported platforms can execute the notebook without Metal acceleration, although training times and numerical results may vary depending on hardware and software configurations.

The notebook contains previously executed outputs, and the `results` directory contains saved model weights, training histories, and evaluation metrics.