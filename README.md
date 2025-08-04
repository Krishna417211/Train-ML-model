# Train-ML-model
# Train a Robot to Draw a Line  
**Linear Regression from Scratch with Python and Gradient Descent**

This project was my first hands-on step into the world of machine learning.  
Rather than using ready-made libraries, I wanted to build something from the ground up — to really understand how machines learn. So I decided to teach a robot how to draw a straight line through some data points — nothing fancy, just a line.

At first glance, it might look simple. But behind that red line on the graph lies an amazing learning journey.

---

## How It Started

I began with a few points on a graph. My goal was to find the line that fits them best.

I tried different values for slope (`m`) and intercept (`c`) myself — I was doing the robot’s job. I’d plot a line, check how close it came to the points, and tweak the numbers again. It worked... kind of. But I knew the real magic happens when **the robot learns on its own**.

So I decided to implement **gradient descent** — a way for the robot to slowly improve its guesses by looking at how wrong it was and taking small steps in the right direction.

---

## What I Learned

Through this project, I learned:
- How linear regression actually works — not just in theory, but in code
- What a "loss function" is and why it matters
- How to calculate gradients and use them to improve a model
- How to visualize the learning process step by step
- Most importantly, I realized that machine learning is just a series of logical steps, not magic

---

## How It Works (In Simple Words)

Here’s the flow:
1. I gave the robot some training data (x and y values)
2. It started with a random guess — just a line on the graph
3. It measured how far off it was (the loss)
4. It ad
