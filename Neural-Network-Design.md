
## Basic Neural Network

### Code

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
![Defs](https://github.com/user-attachments/assets/48a3b428-b785-4428-a229-be62556f9898) <br />

![0](https://github.com/user-attachments/assets/11a6cf1f-09ce-4e34-8cc1-6ac657cb971e) <br />
![1](https://github.com/user-attachments/assets/6a8bf462-49a2-4980-b58c-556433ab1f38) <br />
![2](https://github.com/user-attachments/assets/4a082b37-526c-4e30-90ca-03a2e88df2f4) <br />
![3](https://github.com/user-attachments/assets/2944b05c-613a-4989-ba64-85f171208588) <br />
![4](https://github.com/user-attachments/assets/f6900216-fc25-42e5-a754-f02531b70bd1) <br />
![5](https://github.com/user-attachments/assets/2b8d5a57-cd11-4e7e-b7f2-09c4aeb63c36) <br />
![forward pass summary](https://github.com/user-attachments/assets/531da5a5-f9ce-43de-bb2e-4b51ee735f7f) <br />





