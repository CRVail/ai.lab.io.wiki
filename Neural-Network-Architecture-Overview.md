The NeuralNetwork class implements a feedforward neural network using PyTorch. Below is a detailed description of its structure and operations.


### Code Summary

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


### Breakdown Summary
![Defs](https://github.com/user-attachments/assets/69381ba9-c09d-47de-b748-aa410a1b1cdb) <br />
![0](https://github.com/user-attachments/assets/1b16d9cd-521b-422a-a3e7-74b8604d1933) <br />
![1](https://github.com/user-attachments/assets/f4865761-eb4d-4704-b113-8e1c86e02cc6) <br />
![2](https://github.com/user-attachments/assets/ef481115-6c3e-49b6-949f-a298b4c2d1db)  <br />
![3](https://github.com/user-attachments/assets/4e0f7df2-80b7-4975-a0af-e2774e12671a) <br />
![4](https://github.com/user-attachments/assets/49faf33e-2bb6-448d-8498-3f55d73cf449) <br />
![5](https://github.com/user-attachments/assets/69942927-6f29-45b0-8128-9bf13542c342) <br />
![forward pass summary](https://github.com/user-attachments/assets/c361e519-a40c-49a9-961a-1fd38db2bbb3)















