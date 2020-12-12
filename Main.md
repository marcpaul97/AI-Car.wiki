This is our main function and shows how everything is brought together.
<summary><h1 align = "center"> Main </h1></summary>

1.The first thing we do is def our init class and in this class we implement everything. 

<details>
<summary>init()</summary>

![image](https://user-images.githubusercontent.com/54910993/101969189-15925200-3bf1-11eb-955b-9df7e21fc83a.png)

</details>

2.Next we implement our scan east/north/west/south classes. This is where multiprocessing is implemented. 

<details> 
<summary> Multiprocessing </summary>
<ul><li> We use a simpleQueue and a Queue to transfer variables between processors.</ul></li> 
<ul><li> To assign a process to a processor we use Process(target = , args()). Target is the def we want the processor to execute.</ul></li>
<ul><li> start() is telling the processor to start the task that was assigned to it. </ul></li>
<ul><li> join() is telling the processor to wait until the processor that has started is finished. </ul></li>
</details>


<details>
<summary>Scan A Direction</summary>
<details>
<summary>East </summary>

![image](https://user-images.githubusercontent.com/54910993/101969930-47a5b300-3bf5-11eb-8c5b-19143c8f8ff5.png)

</details>

<details>
<summary>North</summary>

![image](https://user-images.githubusercontent.com/54910993/101969974-981d1080-3bf5-11eb-9c02-8c096fd249b3.png)

</details>

<details>
<summary>West</summary>

![image](https://user-images.githubusercontent.com/54910993/101969985-b256ee80-3bf5-11eb-8164-b544da141c74.png)

</details>

<details>
<summary>South</summary>

![image](https://user-images.githubusercontent.com/54910993/101970002-cf8bbd00-3bf5-11eb-8456-80b747819cce.png)

Since we turn when executing scanSouth(), we have to turn again to face the same way, so when our car tries to move it is moving in the correct direction.

![image](https://user-images.githubusercontent.com/54910993/101970091-580a5d80-3bf6-11eb-9eb5-9ee0cf3a09a8.png)

</details>
</details>

3.We can now tell our car to scan north/south/east/west and put the results in our possible states array.

<details>

<summary>Scan all Directions</summary>

![image](https://user-images.githubusercontent.com/54910993/101970188-f8f91880-3bf6-11eb-9463-a7974ceb1595.png)

</details>

4.Now we tell our car to use our trackers to see if it is on the road or not. A tracker will return True (1) if it is and False (0) if it is not.

<details>
<summary>Trackers</summary>

![image](https://user-images.githubusercontent.com/54910993/101970278-7b81d800-3bf7-11eb-973f-07b52ce04ed4.png)

</details>

5.Here we implement our move for north/south/east/west here. Each move is similar, as they all change the x or y, depending on which direction is selected. Each one utilized multiprocessing and actionCount is increased by 1. If our car moves in any direction, it will end facing forward, which makes it easier to keep track of the x,y position.

<details>
<summary>North</summary>

![image](https://user-images.githubusercontent.com/54910993/101970434-55a90300-3bf8-11eb-9f0f-f9895ff9cfea.png)

</details>

<details>
<summary>South</summary>

![image](https://user-images.githubusercontent.com/54910993/101970394-18447580-3bf8-11eb-9384-fcf355fa6e41.png)

</details>

<details>
<summary>East</summary>

![image](https://user-images.githubusercontent.com/54910993/101970411-3611da80-3bf8-11eb-993b-c86af8baa771.png)

</details>

<details>
<summary>West</summary>

![image](https://user-images.githubusercontent.com/54910993/101970449-6fe2e100-3bf8-11eb-9be7-8dfe44fb3f86.png)

</details>


6.We now write our def to pick the correct direction to move in, once we have the best action. The best action returns in the form of the direction in degrees.

<details>
<summary>Move</summary>

![image](https://user-images.githubusercontent.com/54910993/101970517-e2ec5780-3bf8-11eb-9a83-471960ab944a.png)

</details>

7.As I described earlier, we need to change the trackers input from Booleans to 1s and 0s and put them in the same array as our possible states, so our neural network can use all of the input data to learn from.

<details>
<summary>Put inputs into one array and change booleans to integers</summary>

![image](https://user-images.githubusercontent.com/54910993/101970599-51311a00-3bf9-11eb-9086-27fc4c663913.png)

</details>

8.We now need to give our algorithm rewards. We decided to give our algorithm 1 point if all directions are at least 5cm away from a wall or obstacle, -1 if in any direction our car is closer then 5cm from a wall or obstacle, .25 points if any of the trackers are on the road (black tape), and -.25 if all of our censors are not on the road.

<details>
<summary>Rewards</summary>

![image](https://user-images.githubusercontent.com/54910993/101970785-8722ce00-3bfa-11eb-9c59-8b6445afaa42.png)

</details>

9.Lastly, we create a loop of our car scanning, tracking, updating the neural network, adding the scores, finding the correct action, and moving in that direction. This is the function where everything comes together.

<details>
<summary>Main Function </summary>

![image](https://user-images.githubusercontent.com/54910993/101970853-e41e8400-3bfa-11eb-86a0-e6b14a6c2c58.png)

</details>


