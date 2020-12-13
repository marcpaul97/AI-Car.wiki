![1_3fA77_mLNiJTSgZFhYnU0Q@2x](https://user-images.githubusercontent.com/54910993/102025201-7b531b00-3d64-11eb-84a6-c55002003bda.png)

<p align = "center" >Image of a neural network by Ksenia Sorokina</p>



To implement my neural network I was able to utilize the library torch.nn. Using this library makes working with neural networks fairly easy. I will now walk through how I implemented a neural network and the reasoning behind my choices.
<details>
<summary>Creating Neural Network</summary>
1.The first thing that must be done is to extend nn.module as shown below: 

<details>
<summary>init()</summary>

![image](https://user-images.githubusercontent.com/54910993/101966727-dd861180-3be6-11eb-9dbc-31de30d58629.png)

</details>

2.Next we have to specify the input size, which is how many inputs our neural network will be receiving, for us it is 8, and our output size, which is how many possible actions our neural network can choose from, which in our case is 4 (north, south, east, and west). These two will act as the size for our input layer and our output layer. 

<details>
<summary>Size</summary>

![image](https://user-images.githubusercontent.com/54910993/101967672-7cac0880-3be9-11eb-89c2-0b9c47733a47.png)

</details>

3.To finish creating our neural network, we now must link the input layer to our hidden layer and our hidden layer to our output layer. We must choose the type of weight we want to add to our layers. I chose linear, because the algorithm gave the best results with it and we need to choose the number of neurons in our hidden layer. I chose 30 because it gave the best results, this is something that you have to test to get correct.

<details>
<summary>Linking Layers</summary>

![image](https://user-images.githubusercontent.com/54910993/101967630-525a4b00-3be9-11eb-8510-73f8a53d2dc5.png)

</details>

Our neural network class has now been made! It should look like:

<details>
<summary>Neural Network Class </summary>

![image](https://user-images.githubusercontent.com/54910993/101967706-a36a3f00-3be9-11eb-8ddc-000f1e1977d7.png)

</details>
</details>

Now that we have our neural network built, we need to create our activation function. This function combines the weights from each neuron that is attached to another neuron. The weights are the only variable the neural network is allowed to change. The goal is to have perfect weights, which would allow the algorithm to determine the best action in every possible state.
<details>
<summary>Q-Values</summary>
1. This is relatively simple task, we use the torch.nn.functional.relu function, which creates weights between one layer to another. 

![image](https://user-images.githubusercontent.com/54910993/101967591-1d4df880-3be9-11eb-91e3-62cbf4d7152f.png)

</details>

We have no successfully created a neural network!


