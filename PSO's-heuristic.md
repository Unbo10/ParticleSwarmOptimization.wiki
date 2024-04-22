This is probably the most crucial part of PSO (as in most heuristic algorithms is). It is highly suggested to the reader to re-read it until it is fully understood, although it has been written using analogies based on the ones Kennedy and Eberhart used in [their paper](https://www.cs.tufts.edu/comp/150GA/homeworks/hw3/_reading6%201995%20particle%20swarming.pdf). It should be noted that considering this is an Object Oriented Programming (OOP) project, the diction will have OOP terminology the user is expected to be familiar with.

<h1 id = "heuristic"> The heuristic </h1>

As stated by Jason Brownlee [here](https://machinelearningmastery.com/a-gentle-introduction-to-particle-swarm-optimization/), the heuristic of PSO is:

$$ X^i(t + 1) = X^i(t) + V^i(t + 1) $$

where $X^i(t + 1)$ is the position vector of particle $i$ at the $t+1$-th iteration ($t + 1$ is not multiplying the vector position, it just represents it is a function, as happens with $V$ too), $X^i(t)$ is the same but at the $t$-th iteration, and $V^i(t + 1)$ is the **velocity vector** of particle $i$ at the $t+1$-th iteration.

So, **the position vector is PSO's heuristic**. For now, what is it exactly will be left aside and the focus will be turned to the velocity vector (this will make sense as the reading goes on). 

<h2 id = "velocity"> The velocity vector </h2>

Originally, Kennedy and Eberhart ([p.1946](https://www.cs.tufts.edu/comp/150GA/homeworks/hw3/_reading6%201995%20particle%20swarming.pdf)) proposed a simplified version of the vector that seemed the most efficient in the tests they ran:

$$ v_x[][] = v_x[][] + 2 \cdot rand() \cdot (pbest_x[][] - present_x[][]) $$

$$ + 2 \cdot rand() \cdot (pbest_x[][gbest] - present_x[][]) $$

However, this formula doesn't generalize PSO's heuristic (it is, as said, a simplified version). Plus, the function is in programming or explicitly computational terms, which would be ideal if a functional programming implementation were to be made, but since that is not the case, the version to be used from now onwards will be the one Jason Brownlee proposed [here](https://machinelearningmastery.com/a-gentle-introduction-to-particle-swarm-optimization/), modified slightly to improve its notation for explanatory purposes:

$$ V^i(t + 1) = wV^i(t) + c_1r_1(pbest^i - X^i(t)) + c_2r_2(gbest - X^i(t)) $$

where $r_1$ and $r_2$ are random numbers between 0 and 1, constants $w$, $c_1$ and $c_2$ are parameters to be chosen that will alter how the particles behave, $pbest^i$ is the best value of the vector position for particle $i$ and $gbest$ is the best value of the vector position globally, i.e., of all particles and of all iterations.

This, however, is not the easiest to understand. However, since PSO is inspired by nature, we can get a helping hand from it:

<h3 id = "analogy"> The behaviors of birds in a flock </h3>

Remember [previously]() it was mentioned how birds searched for food and alerted the others when they found a decent amount? Well, that same behavior is modeled in the velocity vector:

Note: the goal here will be for the birds to land at a *cornfield*, as was originally described by Kennedy and Eberhart. Assume they are in a delimited space.

- First, take a look at the first addend in the right-hand side of the equation, $wV^i(t)$. Notice this is the *previous* velocity of particle $i$ and has a weight or a constant, $w$, that defines how much the previous velocity will influence the velocity at the next iteration.
  
  This is the equivalent of the 'stubbornness' of each bird to keep flying in the same direction and speed to avoid wasting energy. It can also be seen as 'exploration capacity', since it is the only addend that doesn't depend on the others' experience nor the bird $i$'s past experience. Consequently, it will lead the bird to unexplored places, which may pay off.

- Secondly, notice the second addend: it includes two constants and a *subtraction*. This subtraction is the distance the particle $i$ needed to travel from its previous position, $X^i(t)$, to reach its best-known position, $pbest^i$, in a single iteration. Considering it is a change in position (a $\Delta X$), after a certain time (an iteration) this addend is actually an *acceleration* ($\Delta X * t$). Again, just like in the first addend, the $r_1$ and $c_1$ weights or constants multiplying the subtraction are weights that determine how quickly the particle tended to return to its best-known position.
  
  Similarly, this is the 'nostalgia' each bird has for the place where he ate the most food throughout its search, $pbest^i$ (just like humans sometimes remember that one meal). In addition, just like happens to humans, nostalgia can drive a bird to $pbest^i$ only so much, and that's what $c_1$ represents. Similarly, the random weight $r_1$ is a feature of memory: nostalgia only hits when a moment in the past is remembered. How much detail can be gathered from it or how often it is remembered varies each time, so that is why $r_1$ is random.

- Lastly, the third addend is pretty similar to the second one, including two constants and a subtraction. The only difference is in the subtraction: this time it represents the change in the vector position ($\Delta X$) that needed to happen to particle $i$ to go from its previous position, $X^i(t)$, to the global best position (the best position achieved by any particle at some iteration), $gbest$. Again, this represents an acceleration, and the weights $c_1$ and $r_1$ represent how fast that change in position happened.

  Comparingly, this is each bird's 'envy' for the place where the most amount of food was found, $gbest$. Arguably, it is not the best term since the bird who actually found that place has instead 'generosity', but it will be left like this for now (it was proposed this way in the original paper too). The birds in the flock may be extremely jealous and might rush to $gbest$, or they might let the nearest birds enjoy and the others will keep searching for more food. This is formalized in the constant $c_2$. On the other hand, some birds might randomly have an envy boost and rush to $gbest$. That is represented as $r_2$.

So overall, the velocity vector is the **representation of the behavior** of each particle in the swarm, that can be modified or tuned, amplifying or reducing the effect of the particle's stubbornness (previous velocity), nostalgia (acceleration toward personal best), and envy (acceleration toward global best).

<h3 id = "physics"> Landing metaphor airplane at Physics airport </h3>

Throughout the analogy with the flock, terms like acceleration, velocity, distance and position were used. Physics was not introduced although all of them belong to it, but there is a term missing in the metaphor that will clarify the velocity vector even more: force.

Recall the velocity vector's equation:

$$ V^i(t + 1) = wV^i(t) + c_1r_1(pbest^i - X^i(t)) + c_2r_2(gbest - X^i(t)) $$

Now recall kinematics' acceleration equation:

$$ v_f = v_i + at $$

where $v_f$ is the final velocity (after a time interval), $v_o$ is the initial velocity (at the start of the time interval), $a$ is the -constant- acceleration, and $t$ is the ending time minus the start time.

Finally, recall the definition of [force in classical mechanics](https://en.wikipedia.org/wiki/Momentum#:~:text=Momentum%20is%20a%20vector%20quantity,are%20described%20in%20one%20dimension.):

$$ F = \frac{d}{dt}(mv) = m\frac{\Delta v}{\Delta t} = ma $$

with the same terminology as in the previous equation. Notice any similarities? No? Here is a hint: $F = ma \rightarrow \frac{F}{m} = a$. Now, remember the subtractions in the two last addends were actually an acceleration? Can't they be evaluated in this equation? *Yes!* They absolutely can. Plus, each are multiplied by a weight $c_n$... what if it was used as the weight, $m$, in the equation? We obtain an acceleration in terms of a **force**:

$$ \frac{pbest^i - X^i(t)}{c_1^{-1}} = a, \frac{gbest - X^i(t)}{c_2^{-1}} = a $$

In addition, $wV^i(t)$ is simply the initial velocity, $v_i$, in kinematics' equation. What is crucial to grasp, though, is the particles are changing their speed and direction thanks to nothing but a force that triggers a change in velocity in accordance with some personal best and global best position vectors. So the vector is just a translation to mathematical terms of a behavior conditioned by feelings (nostalgia and envy) that act as forces and stubbornness that acts as a velocity.

<h2 id = "position"> Back to the position vector (the heuristic) </h2>

With the position vector clarified, the definition of the position vector should make more sense:

$$ X^i(t + 1) = X^i(t) + V^i(t + 1) $$

The following position vector of particle $i$ will be determined by the current position vector plus the 'behavior' -or the change of it- of particle $i$ after an iteration.

So PSO's heuristic is a recursive function, but it requires an a priori definition to set the starting position, $X(0)$. This will mean, for the flock of birds, the density of food in a terrain explored at moment $t$ (that's how it can be measured which terrain is better or worse), but in general, it is usually determined by a mathematical function, often non or hardly-differentiable. 

Therefore, the position vector is actually not a position vector, but a goal vector which takes as input a spatial or contextual vector and returns a meaningful value in the search of a goal. It was named position vector though because in functions the returned output is also a position, and it will be considered like it in the following pages.

## Weight values

The constants $w$, $c_1$, and $c_2$ will be fixed in the calculation of the velocity vector, so what values should they take?

According to [Kennedy and Eberhart](#heuristic), values $w = 1$ and $c_1=c_2=2$ showed the best performance. The reasoning behind the values has to do with stochastic calculations which will not be analyzed in detail.

However, in a more recent [paper](https://www.matec-conferences.org/articles/matecconf/pdf/2016/26/matecconf_mmme2016_02019.pdf), an even more refined formula for $w$ was given, but most importantly it states the values of $w$ are often in the interval $[0.9, 0.4]$. Also, it cites another research that concluded that $c_1 = c_2 = 2.05$, although immediately after it reports the findings of another research that found $c_1=2.8 \neq c_2$ proved to be more efficient, but that conclusion was particular and not general. In consequence, all the values will be tested in the PSO implementation to be presented in the next pages to find particular-wise values for the weights.
