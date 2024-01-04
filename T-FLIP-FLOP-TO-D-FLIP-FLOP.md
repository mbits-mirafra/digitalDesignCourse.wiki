**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [D flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop)


![D TRUTH TABLE drawio](https://user-images.githubusercontent.com/73732585/225288011-b2097ab4-3d52-47cd-b04a-918da5ddd9af.png)


**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is [T flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop)

![EXC T drawio](https://user-images.githubusercontent.com/73732585/225288086-0bce0f5f-d973-4dba-a060-56803cedf79b.png)


**Step 3: The conversion table, which is a combination of truth table and excitation table**

To implement a [D flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop) from T flip-flop is as follows

![T TO D COMB drawio](https://user-images.githubusercontent.com/73732585/225288653-17b34bb0-bf21-4426-ae0c-08a52d17337c.png)


**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**

In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is T.

Therefore, write the Boolean expression for T from the conversion table using K-Maps.

K-Map for T:

![image](https://user-images.githubusercontent.com/73732585/225288715-be8d699d-6877-4af1-a1c0-8d08c30c2f1f.png)

Expression for T would be

![EXPRESSION drawio](https://user-images.githubusercontent.com/73732585/225289632-0ff2b22f-05a6-42ce-a2b7-565ae94788ab.png)


**Step 5: Draw the circuit for implementing D flip-flop from T flip-flop**

For this, connect the input of the [T flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop) to the circuit of the Boolean expression for T.

Therefore, the circuit would be:

![image](https://user-images.githubusercontent.com/73732585/228819198-368a88a0-3618-4dc9-8045-1d0615d2115e.png)

T flip-flop designed to behave as a D flip-flop using (a) an XOR gate and (b) NOT, AND, and OR gates