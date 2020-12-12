Here we will explain how to make a replay memory for our car. The replay memory is important, because it is the object that stores all of the previous states, actions, and rewards.


 <summary><h1 align="center">Replay Memory</h1></summary>

1.The first thing we must do implement an init def with capacity, which is the number of previous states we want the algorithm to reference from and the memory, which is what we want to store the previous states in.

<details>
<summary>init()</summary>

 ![image](https://user-images.githubusercontent.com/54910993/101967951-ce08c780-3bea-11eb-8388-e04bc890e416.png)

</details>

2.We now need to create a function to add or push an event into the memory. This is a very simple task as it is appending a truple into an array. If the size of memory is larger than capacity, we delete the entry at memory[0], since that was the last item in the array.

<details>
<summary>Push to memory</summary>

![image](https://user-images.githubusercontent.com/54910993/101968031-2c35aa80-3beb-11eb-80ef-ea5517506d68.png)

</details>

3.Lastly, we need a way for our algorithm to get a sample of the data, since we don't have many events in memory (100), we can allow the algorithm to take samples of the events to produce more accurate results. We use zip, since it is a relatively big chunk of memory for a raspberry pi, and we use the random.sample def to get a random sample of size batch size. Lastly we use map to unzip the data, and we use torch.cat to link the samples together.

<details>
<summary>Sample Data</summary>

![image](https://user-images.githubusercontent.com/54910993/101968190-d6153700-3beb-11eb-9a83-b131a5648976.png)

</details>

We have now created our Replay Memory class!