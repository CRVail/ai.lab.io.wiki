
## Basic Neural Network


    `def __init__(self, input_size, hidden_size, num_classes):`
        `super(NeuralNetwork, self).__init__()`
        `self.l1 = nn.Linear(input_size, hidden_size) `
        `self.l2 = nn.Linear(hidden_size, hidden_size) `
        `self.l3 = nn.Linear(hidden_size, num_classes)`
        `self.relu = nn.ReLU()`
    
    `def forward(self, x):`
        `out = self.l1(x)`
        `out = self.relu(out)`
        `out = self.l2(out)`
        `out = self.relu(out)`
        `out = self.l3(out)`
        `return out`



The neural network defined in the code can be represented as:

Given:
- `input_size`: Dimensionality of the input features (denoted as \( D_{in} \))
- `hidden_size`: Dimensionality of the hidden layer (denoted as \( D_{hidden} \))
- `num_classes`: Number of output classes (denoted as \( D_{out} \))

Operations:
- `self.l1 = nn.Linear(input_size, hidden_size)`: This initializes a linear transformation (or fully connected layer) from the input features to the hidden layer. Mathematically, this can be represented as:
  \[
  \text{Layer 1 (L1)}: \quad \mathbf{z}^{(1)} = \mathbf{x} \cdot \mathbf{W}^{(1)} + \mathbf{b}^{(1)}
  \]
  where \( \mathbf{x} \) is the input vector of size \( D_{in} \), \( \mathbf{W}^{(1)} \) is a weight matrix of size \( D_{in} \times D_{hidden} \), and \( \mathbf{b}^{(1)} \) is a bias vector of size \( D_{hidden} \).

- `self.relu = nn.ReLU()`: ReLU (Rectified Linear Unit) activation function applied element-wise after each linear transformation. It introduces non-linearity to the model.

- `self.l2 = nn.Linear(hidden_size, hidden_size)`: Another linear transformation from the first hidden layer to the second hidden layer:
  \[
  \text{Layer 2 (L2)}: \quad \mathbf{z}^{(2)} = \text{ReLU}(\mathbf{z}^{(1)} \cdot \mathbf{W}^{(2)} + \mathbf{b}^{(2)})
  \]
  where \( \mathbf{z}^{(1)} \) is the output from L1, \( \mathbf{W}^{(2)} \) is a weight matrix of size \( D_{hidden} \times D_{hidden} \), and \( \mathbf{b}^{(2)} \) is a bias vector of size \( D_{hidden} \).

- `self.l3 = nn.Linear(hidden_size, num_classes)`: Final linear transformation to produce the output logits (scores) for each class:
  \[
  \text{Layer 3 (L3)}: \quad \mathbf{z}^{(3)} = \mathbf{z}^{(2)} \cdot \mathbf{W}^{(3)} + \mathbf{b}^{(3)}
  \]
  where \( \mathbf{z}^{(2)} \) is the output from L2, \( \mathbf{W}^{(3)} \) is a weight matrix of size \( D_{hidden} \times D_{out} \), and \( \mathbf{b}^{(3)} \) is a bias vector of size \( D_{out} \).

- `self.forward(self, x)`: The method that defines the forward pass of the neural network. Given an input \( \mathbf{x} \), it computes the output \( \mathbf{z}^{(3)} \) through sequential application of the layers and activation function.

Thus, the entire neural network can be expressed algebraically as:
\[
\mathbf{z}^{(3)} = \text{Linear}(\text{ReLU}(\text{Linear}(\text{ReLU}(\text{Linear}(\mathbf{x}))))
\]
where each `Linear` operation represents a fully connected layer and `ReLU` represents the activation function applied element-wise.


