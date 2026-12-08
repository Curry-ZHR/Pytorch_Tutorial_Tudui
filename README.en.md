# Learning PyTorch

[中文](README.md) · **English**

I started this repository when I was new to deep learning and working through Xiaotudui’s introductory PyTorch course. It contains the TensorBoard logs I saved while learning to load data with `DataLoader`, use pooling and activation layers, and build a network.

## Exercises

- Loading data in batches with `DataLoader`. [`dataloader/`](dataloader/)
- TensorBoard records from earlier exercises. [`logs/`](logs/)
- Experiments with max pooling and ReLU. [`logs_maxpools/`](logs_maxpools/) · [`logs_ReLU/`](logs_ReLU/)
- Building a network with `nn.Sequential`. [`logs_seq/`](logs_seq/)

My original exercise directories were `pytorch-tutorial` and `pytorchlearning`. The remote repository has only Git commit references for those two paths, so a standard clone cannot retrieve the Python source files inside them.

## View the Experiment Logs

Run these commands in an active Python environment.

```bash
git clone --depth 1 https://github.com/Curry-ZHR/Pytorch_Tutorial_Tudui.git
cd Pytorch_Tutorial_Tudui
python -m pip install tensorboard
tensorboard --logdir logs_seq
```

Once TensorBoard starts, open the **Graphs** tab to view the network structure. To view another exercise, pass its directory name to `--logdir`. [Open TensorBoard](http://localhost:6006)

## Course

Thanks to Xiaotudui for sharing this introductory course. [PyTorch Deep Learning Quickstart on Bilibili (Chinese)](https://www.bilibili.com/video/BV1hE411t7RN/)
