This is probably the most crucial part of PSO (as in most heuristic algorithms is). It is highly suggested to the reader to re-read it until it is fully understood, although it has been written using analogies based on the ones Kennedy and Eberhart used in [their paper](https://www.cs.tufts.edu/comp/150GA/homeworks/hw3/_reading6%201995%20particle%20swarming.pdf). It should be noted that, considering this is an Object Oriented Programming (OOP) project, the diction will have OOP terminology the user is expected to be familiar with.

<h2 id = "heuristic"> The heuristic <h2>

As stated by Jason Brownlee [here](https://machinelearningmastery.com/a-gentle-introduction-to-particle-swarm-optimization/), the heuristic of PSO is:

$$ X^i(t + 1) = X^i(t) + V^i(t + 1) $$

where $X^i(t + 1)$ is the vector position of particle $i$ at the $t+1$-th iteration ($t + 1$ is not multiplying the vector position, it just represents it is a function, as happens with $V$ too), $X^i(t)$ is the same but at the $t$-th iteration, and $V^i(t + 1)$ is the **velocity vector** of particle $i$ at the $t+1$-th iteration.

So, **the position vector is PSO's heuristic**. For now, what exactly is the heuristic will be left aside and the focus will be turned to the velocity vector (this will make sense as the reading goes on). 

<h2 id = "velocity"> The velocity vector <h2>

Originally, Kennedy and Eberhart ([p.1946](https://www.cs.tufts.edu/comp/150GA/homeworks/hw3/_reading6%201995%20particle%20swarming.pdf)) proposed a simplified version of the vector that seemed the most efficient in the tests they ran:

$$ v_x\[\]\[\] = v_x\[\]\[\] + 2 \cdot rand\(\) \cdot (pbest_x\[\]\[\] - present_x\[\]\[\]) $$

$$ + 2 \cdot rand\(\) \cdot (pbest_x\[\]\[gbest\] - present_x\[\]\[\]) $$

However, this formula doesn't generalize PSO's heuristic (it is, as said, a simplified version). Plus, the function is in programming or explicitly computational terms, which would be ideal if a functional programming implementation were to be made, but since that is not the case, the version to be used from now onwards will be the one Jason Brownlee proposed [here](https://machinelearningmastery.com/a-gentle-introduction-to-particle-swarm-optimization/), modified slightly to improve its notation for explanatory purposes:

$$ V^i(t + 1) = wV^i(t) + c_1r_1(pbest^i - X^i(t)) + c_2r_2(gbest - X^i(t)) $$

where $ r_1 $ and $ r_2 $ are random numbers between 0 and 1, constants $ w $, $ c_1 $ and $ c_2 $ are parameters to be chosen that will alter how the particles behave, $ pbest^i $ is the 

[//]: # (TODO: Do the analogy between Physics/vectors and social behavior: the velocity vector can be rewritten as stubbornness = previous stubbornness + nostalgia + envy of the best, and the heuristic is therefore spot to explore = previous spot explored + stubbornness).





