This is the class that does the "thinking" for our algorithm and it is the bulk of our code as well.

<summary><h1 align = "center"> Deep Q-Learning </h1>

1. We must put all of our variables from our main class in our init to make it easier to manipulate data. This also makes it less confusing to read.

![image](https://user-images.githubusercontent.com/54910993/101968588-f3e39b80-3bed-11eb-832a-9955280c6441.png)

2. Next we need to make a def to select the best action. We have to use with torch.no_grad() to be able to manipulate the data. torch.no_grad() disable back propagation for anything within its loop. Next we use torch.functional.softmax and multiply the results by 100 to get the probability of each state being the best next state. Afterwards we create a multinomial to find the best next state, which is the largest multinomial. Finally, we return the data with the best next action.

![image](https://user-images.githubusercontent.com/54910993/101968753-ac114400-3bee-11eb-8fce-2dfcf7ec7f95.png)

3. Now that we have selected the best option we make our neural network update each weight via back propagation. We first receive the outputs from our sample data which includes the action made right before calling this def. We use that data to try to predict the previous states probabilities, and then we calculate how far away we are from what the actual probabilities are and what our algorithm predicted our probabilities are supposed to be. Lastly we call optimizer.zero_grad() because we do not want our algorithm to point to any minimum/maximum, we want our algorithm to update the weights. We update the weights via td_loss.backward() and self.optimizer.step().

![image](https://user-images.githubusercontent.com/54910993/101969001-0bbc1f00-3bf0-11eb-836d-21e5e3eaf6b7.png)

4. Lastly, we need to tell our agent that it has moved and there is a new state. We need to add the previous events into our memory, use our selectAction() function to find the best action, and update the last action, last state, last score and the reward window.

![image](https://user-images.githubusercontent.com/54910993/101969084-7705f100-3bf0-11eb-923b-dc82da8a790b.png)

5. We added a def to return the total score of the algorithm by making it sum the reward window. 

![image](https://user-images.githubusercontent.com/54910993/101969108-a4529f00-3bf0-11eb-97e0-deac1d6813ec.png)


We have now successfully create our Deep Q-Learning Class!