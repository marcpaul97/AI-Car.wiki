Throughout the project there were multiple road bumps that I ran into. The three main challenges that I had to overcome, in which I did not plan for, were severe hardware issues, driver issues, and my lack of knowledge about raspberry pi.

<details>
<summary>Hardware Issues</summary>

Building the Yahboom G1 Tank took longer than expected because of the lack of available instructions and resources. Yahboom is a Chinese based company, so there was little to no customer support if there was an issue. When I did contact customer support, they did not understand what I was asking. The main hardware issues came with when the car needed to turn. The treads do not fit perfectly into the wheels, which means the car would either turn correctly, turn correctly and then continue to turn, or not completely turn. 

Other minor hardware issues were the needed to tighten each screw every week, as they continually came loose. This was more of an annoyance than an issue.

</details>

<details>
<summary>Driver Issues</summary>

This issue turned out to be the downfall of my project. The driver issue is in the distance scanner, after completing a distance scan, instead of sleeping, the drivers allow the scanner to go into a busy wait, which continually increased the workload of the processor, heating the CPU, and eventually causing the program to crash. There is two possible work arounds to this issue, the first is to edit the drivers code and the second would be to use a different distance scanner which has uses different drivers.

</details>

<details>
<summary>Raspberry Pi</summary>

Before I began this project, I had never used a raspberry pi, and my goal of this project was to focus on the software side of the project. This caused for a great learning environment! I was able to learn via trial and error and I would take a snapshot of the operating system just in case I broke anything. I do feel like I have become familiar with linux calls and I am able to debug in linux much easier. I have constantly monitored the CPU usage, memory usage, and the temperatures of the CPU. The reason I did this was because of the Driver issues I mentioned above.

</details>