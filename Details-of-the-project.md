I implement the most basic attack which assumes the adversary has the data which comes from the same distribution as the target model’s training dataset. I evaluated the mentioned method on real-world datasets: (1) CIFAR-10, (2) CIFAR-100, (3) MNIST, (4) KMNIST, and (5) FashionMNIST using classification as the task performed by the target ML models built on these datasets. I used the framework PyTorch for the target and the shadow models and light gradient boosting for the attack model. I have implemented regularization techniques such as L2_regularization and Dropout as defense strategies.

Tested on python 3.5 and torch 1.0. We Can also use Google collab for the same.

## Configuration

in the file `config/config.yaml`, you will find the different settings you can change.

## Running experiments

By running main.py, you start the statistic proposed in `statistics.type` in the `config.yaml`. 
`training_size` will test all the values in `training_size_value`
`overfitting` will test all the values in `epoch_value`
`number_shadow` will test all the values in `number_shadow_value`
