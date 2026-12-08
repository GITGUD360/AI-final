# XOR with a Two-Layer Neural Network

**Name:** Ankit Saini  |  **Student ID:** 242084<br>
**Course:** Artificial Intelligence  |  **Professor:** Prof. Songhue Yui

A neural network with one hidden layer and one output layer (2 inputs → 2 hidden neurons with tanh → 1 output neuron with sigmoid), written from scratch with NumPy and trained with gradient descent to learn XOR.

| File | What it is |
|---|---|
| [`xor_nn.ipynb`](xor_nn.ipynb) | The code. The notebook already shows the training run, results and plots. |
| [`REPORT.pdf`](REPORT.pdf) | The report: running process and results, trained weights and biases, and the activation functions used. |

## How to run

```
pip install numpy matplotlib
```

Then open `xor_nn.ipynb` in Jupyter, VS Code or Google Colab and run all cells. The random seed is fixed, so you get the same numbers as in the report.

## Results

| x1 | x2 | target | network output | predicted |
|:--:|:--:|:--:|:--:|:--:|
| 0 | 0 | 0 | 0.00045 | 0 |
| 0 | 1 | 1 | 0.99918 | 1 |
| 1 | 0 | 1 | 0.99918 | 1 |
| 1 | 1 | 0 | 0.00039 | 0 |

Accuracy 100% (4/4), final loss 0.000624 after 10,000 epochs (learning rate 0.5).
