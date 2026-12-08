# PyTorch 入门学习记录

**中文** · [English](README.en.md)

这是我刚开始学深度学习时，跟着小土堆的 PyTorch 入门课边看边练留下的记录。从用 `DataLoader` 读取数据，到尝试池化、激活函数和搭建网络，这里保留了当时的 TensorBoard 实验日志。

## 学习内容

- 用 `DataLoader` 按批次读取数据。 [`dataloader/`](dataloader/)
- 早期练习留下的 TensorBoard 记录。 [`logs/`](logs/)
- 最大池化和 ReLU 激活函数的练习。 [`logs_maxpools/`](logs_maxpools/) · [`logs_ReLU/`](logs_ReLU/)
- 用 `nn.Sequential` 搭建网络的练习。 [`logs_seq/`](logs_seq/)

`pytorch-tutorial` 和 `pytorchlearning` 是当时的练习目录。远程仓库只保留了这两个目录的 Git 提交引用，普通克隆无法取得其中的 Python 源码。

## 查看实验日志

在已激活的 Python 环境里运行下面的命令。

```bash
git clone --depth 1 https://github.com/Curry-ZHR/Pytorch_Tutorial_Tudui.git
cd Pytorch_Tutorial_Tudui
python -m pip install tensorboard
tensorboard --logdir logs_seq
```

启动后，在浏览器打开 TensorBoard，进入 **Graphs** 标签页查看网络结构。想看其他练习时，把 `--logdir` 的值换成上面对应的目录名。 [打开 TensorBoard](http://localhost:6006)

## 课程来源

感谢小土堆分享这门入门课。 [《PyTorch 深度学习快速入门教程》｜B 站](https://www.bilibili.com/video/BV1hE411t7RN/)
