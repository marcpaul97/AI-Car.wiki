The goal of this project was to create an algorithm in python that can be executed on a Raspberry pi, car kit, which avoids walls, detects if it is on a road, and determines the best action to produce the best next state. There are several components of this project, the Raspberry pi car, the neural network, the code to control the cars inputs and output.

**Neural Network:**
  
  I implemented a neural network which had an input of 8 (scanning north, south, east, and west and another 4 tracking sensors).
  This neural network used a soft max to determine which possible action would return the highest score.
  Back propagation was used to update the neural network.
  The neural network had a memory of the last 100 actions/states
  

**Raspberry Pi Car Code:**

  The code that was included with my car kit was easy to edit and it fit exactly what I needed it to do.
  The edits from the code are very minimal, I changed the position of when the car sleeps and I removed the loops within the code, so I could scan, 
  move, or track by calling a function instead of the car executing multiple processes at once.


**Multiprocessing:**
  
  Even though I did not know what multiprocessing was at the beginning of this project, I now understand that it allows a process in which the 
  programmer specifies to run on a different processor.
  By using multiprocessing I was able to lower the load of the processer running my main code and utilize the four cores in the raspberry pi 3B+ 
  model.
  


**Raspberry Pi Car:**
 
  I chose to use the Yahboom G1 Tank kit: https://www.amazon.com/gp/product/B07KRVBGQM/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1
  I would not recommend this car kit though, because if you want to use it, you will need to manually edit the drivers.
  This turned out to be a huge problem for me, which allowed me to explore multiprocessing.