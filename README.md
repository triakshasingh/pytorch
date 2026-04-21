# PyTorch Learning Notebooks

A collection of Jupyter notebooks exploring core PyTorch concepts from the ground up.

## Notebooks

| Notebook | Description |
|---|---|
| [pytorch_tensor.ipynb](pytorch_tensor.ipynb) | Tensor creation, indexing, slicing, operations, and NumPy interoperability |
| [pytorch_autograd.ipynb](pytorch_autograd.ipynb) | Automatic differentiation with `requires_grad`, backpropagation, and gradient computation using ResNet18 |
| [neural_network.ipynb](neural_network.ipynb) | Building a CNN with `nn.Module` (conv + pooling + fully connected layers), loss functions, and SGD optimization |
| [classifier.ipynb](classifier.ipynb) | Classifier implementation |

## Topics Covered

- Tensor creation from lists, NumPy arrays, and built-in initializers (`ones`, `zeros`, `rand`)
- Tensor attributes: shape, dtype, device
- In-place and element-wise operations
- NumPy bridge (shared memory between tensors and arrays)
- Autograd: computational graphs, `.backward()`, gradient verification
- CNN architecture with `Conv2d`, `MaxPool2d`, `Linear`, and `ReLU`
- Loss functions: `MSELoss`
- Optimizers: `SGD` with manual and `optim`-based weight updates

## Requirements

```
torch
torchvision
numpy
jupyter
```

Install with:

```bash
pip install torch torchvision numpy jupyter
```
