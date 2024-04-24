This is probably the most crucial part of PSO (as in most heuristic algorithms is). It is highly suggested to the reader to re-read it until it is fully understood, although it has been written using analogies based on the ones Kennedy and Eberhart used in [their paper](https://www.cs.tufts.edu/comp/150GA/homeworks/hw3/_reading6%201995%20particle%20swarming.pdf). It should be noted that considering this is an Object Oriented Programming (OOP) project, the diction will have OOP terminology the reader is expected to be familiar with.

<h2 id = "position"> The position vector</h2>

As stated by Jason Brownlee [here](https://machinelearningmastery.com/a-gentle-introduction-to-particle-swarm-optimization/), the position vector of PSO is:

$$ X^i(t + 1) = X^i(t) + V^i(t + 1) $$

where $X^i(t + 1)$ is the position vector of particle $i$ at the $t+1$-th iteration ($t + 1$ is not multiplying the vector position, it just represents it is a function, as happens with $V$ too), $X^i(t)$ is the same but at the $t$-th iteration, and $V^i(t + 1)$ is the **velocity vector** of particle $i$ at the $t+1$-th iteration.

To clarify, although it is seen as a function in the above expression, in the actual implementation it would be a list of vectors to which new ones will be added using the recursive function defined in the expression, plus, the input is just a reference to access the position in the list. Also, this is done to avoid confusion when naming it (it will seem it is a function although it is not in programming terms).

<h2 id = "velocity"> The velocity vector </h2>

Originally, Kennedy and Eberhart ([p.1946](https://www.cs.tufts.edu/comp/150GA/homeworks/hw3/_reading6%201995%20particle%20swarming.pdf)) proposed a simplified version of the velocity vector that seemed the most efficient in the tests they ran:

$$ v_x[][] = v_x[][] + 2 \cdot rand() \cdot (pbest_x[][] - present_x[][]) $$

$$ + 2 \cdot rand() \cdot (pbest_x[][gbest] - present_x[][]) $$

However, this formula doesn't generalize the computation of the vector position (it is, as said, a simplified version). Plus, the function is in programming or explicitly computational terms, which would be ideal if a functional programming implementation were to be made, but since that is not the case, the version to be used from now onwards will be the one Jason Brownlee proposed [here](https://machinelearningmastery.com/a-gentle-introduction-to-particle-swarm-optimization/), modified slightly to improve its notation for explanatory purposes:

$$ V^i(t + 1) = wV^i(t) + c_1r_1(pbest^i - X^i(t)) + c_2r_2(gbest - X^i(t)) $$

where $r_1$ and $r_2$ are random numbers between 0 and 1, constants $w$, $c_1$ and $c_2$ are parameters to be chosen that will alter how the particles behave, $pbest^i$ is the best value of the vector position for particle $i$ and $gbest$ is the best value of the vector position globally, i.e., of all particles and all iterations.

This, however, is not the easiest to understand. Yet, since PSO is inspired by nature, we can get a helping hand from it:

<h3 id = "analogy"> The behaviors of birds in a flock </h3>

Remember [previously](https://github.com/Unbo10/LaHerencia/wiki/PSO's-inspiration) it was mentioned how birds searched for food and alerted the others when they found a decent amount? Well, that same behavior is modeled in the velocity vector:

Note: the goal here will be for the birds to land at a *cornfield*, as was originally described by Kennedy and Eberhart. Assume they are in a delimited space.

- First, take a look at the first addend in the right-hand side of the equation, $wV^i(t)$. Notice this is the *current* velocity of particle $i$ and has a weight or a constant, $w$, that defines how much the previous velocity will influence the velocity at the *next iteration*. $w$ is most-known as the **intertia coefficient**.
  
  This is the equivalent of the 'stubbornness' of each bird to keep flying in the same direction and speed to avoid wasting energy (that is why it is named the *intertia* coefficient). It determines the 'exploration capacity', since it is the only addend that doesn't depend on the others' experience nor the bird $i$'s past experience. Consequently, it will lead the bird to unexplored places, which may pay off.

- Secondly, notice the second addend: it includes two constants and a *subtraction*. This subtraction is the distance the particle $i$ needs to travel from its current position, $X^i(t)$, to reach its best-known position, $pbest^i$, in a single iteration. Considering it is a change in position (a $\Delta X$), after a certain time (an iteration) this addend is actually an *acceleration* ($\Delta X * t$). Again, just like in the first addend, the $r_1$ (random) and $c_1$ (fixed) weights or constants multiplying the subtraction are weights that determine how quickly the particle tended to return to its best-known position. To bear in mind, $c_1$ is known as the **cognitive coefficient**.
  
  Similarly, this is the 'nostalgia' each bird has for the place where he ate the most food throughout its search, $pbest^i$ (just like humans sometimes remember that one meal). In addition, just like happens to humans, nostalgia can drive a bird to $pbest^i$ only so much, and that's what $c_1$ represents (how much conscience weighs in each bird's decisions). Similarly, the random weight $r_1$ is a feature of memory: nostalgia only hits when a moment in the past is remembered. How much detail can be gathered from it or how often it is remembered varies each time, so that is why $r_1$ is aleatory.

- Lastly, the third addend is quite similar to the second one, including two constants and a subtraction. The only difference is in the subtraction: this time it represents the change in the vector position ($\Delta X$) that needs to happen to particle $i$ to go from its current position, $X^i(t)$, to the global-best position (the best position achieved by any particle at some iteration), $gbest$. Again, this represents an acceleration, and the weights $c_2$ -the **social coefficient**- and $r_2$ (random) represent how fast that change in position happened.

  Comparingly, this is each bird's 'fraternity' for the place where the most food was found, $gbest$. Although envy was the term proposed in the original paper, fraternity refers better to the sharing of knowledge the birds do with each other to benefit the flock; in other words, it means the swarm acts as a *society* (there the reason for the coefficient's name). The birds in the flock may share everything with each other and fully trust each other or they might not be friendly at all and keep all the food for themselves, distrusting all the others. This is formalized in the constant $c_2$. On the other hand, the changing environment could trigger a change in each bird's social behavior. Since the environment is unknown, a random value, $r_2$, represents it.

So overall, the velocity vector is the **representation of the behavior** of each particle in the swarm, that can be modified or tuned, amplifying or reducing the effect of the particle's stubbornness (previous velocity), nostalgia (acceleration toward personal best), and fraternity (acceleration toward global best).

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

In addition, $wV^i(t)$ is simply the initial velocity, $v_i$, in kinematics' equation. What is crucial to grasp, though, is the particles are changing their speed and direction thanks to nothing but a force that triggers a change in velocity in accordance with some personal best and global best position vectors. So the vector is just a translation to mathematical terms of a behavior conditioned by feelings (nostalgia and fraternity) that act as forces and stubbornness that acts as a velocity.

### Weight values

The constants $w$, $c_1$, and $c_2$ will be fixed in the calculation of the velocity vector, so what values should they take?

According to [Kennedy and Eberhart](#heuristic), values $w = 1$ and $c_1=c_2=2$ showed the best performance. The reasoning behind the values has to do with stochastic calculations which will not be analyzed in detail.

However, in a more recent [paper](https://www.matec-conferences.org/articles/matecconf/pdf/2016/26/matecconf_mmme2016_02019.pdf), an even more refined formula for $w$ was given, but most importantly it states the values of $w$ are often in the interval $[0.9, 0.4]$. Also, it cites another research that concluded that $c_1 = c_2 = 2.05$, although immediately after it reports the findings of another research that found $c_1=2.8 \neq c_2$ proved to be more efficient, but that conclusion was particular and not general. In consequence, all the values will be tested in the PSO implementation to be presented in the next pages to find particular values for the weights.

<h2 id = "position"> Back to the position vector </h2>

With the position vector clarified, the definition of the position vector should make more sense:

$$ X^i(t + 1) = X^i(t) + V^i(t + 1) $$

The following position vector of particle $i$ will be determined by the current position vector plus the 'behavior' -or the change of it- of particle $i$ after an iteration. 

Now, you have probably noticed the heuristic has not been mentioned yet, although it is what this page is all about. The reason for that is that the heuristic **is not** the position vector, rather, the position vector is its input. So, with it clarified, the heuristic can finally be presented:

<h1 id = "heuristic"> The awaited heuristic of PSO </h1>

It might be a bit disappointing to the reader, but PSO's heuristic is just a function that takes as input any well-defined position vector and returns a meaningful value (could be a vector):

$h(X^i(t)) = h(X^i(t - 1) + V^(t))$

Think of the heuristic, going back to the flock of birds, as the function that relates the amount of food (output) present in a place or position (input). In consequence, both $gbest$ and $pbest^i$ will be a value returned by the heuristic $h$. That is the exact reason it is required by the algorithm to work: it returns how close or far away is the particle to the goal.

In the following pages, the reader will observe how the heuristic is chosen to test an implementation of PSO in ``Python``.
