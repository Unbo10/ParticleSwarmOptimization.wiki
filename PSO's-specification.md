Recall [PSO's definition](https://github.com/Unbo10/LaHerencia/wiki/PSO:-what-it-is). So far, it is known there is a method to solve certain kinds of problems efficiently and starting with almost nothing, but how does it really work?

## PSO is an algorithm

Recall the definition of an algorithm[³](https://www.geeksforgeeks.org/fundamentals-of-algorithms/):

> An algorithm is a finite sequence of well-defined instructions that can be used to solve a computational problem. It provides a step-by-step procedure that converts an input into a desired output.

So far PSO has been seen as a method to solve a problem using swarm intelligence, but after all, it uses a heuristic function, so it solves the problem by means of computing certain outputs given certain inputs; it is an algorithm.

PSO's step-by-step guide

Prior to the steps, recall there needs to be a swarm of particles considered under the problem's circumstances. The particles behave according to a heuristic (function) and have a common and an individual goal -that should be the same-. Bear in mind the following is not PSO as was conceived by its [authors](https://www.cs.tufts.edu/comp/150GA/homeworks/hw3/_reading6%201995%20particle%20swarming.pdf), instead, it is an attempt to generalize PSO to 'general' contexts as most algorithms are. With that said, these are the steps to do a PSO.

1. Initialize a swarm of particles (meaning, at least, to state the number of particles in the swarm).

2. Set or initialize randomly (or with given initial conditions) the position vector of all the particles in the swarm. This could vary depending on the context. For example, in functions, it will mean assigning coordinates in the coordinate system to work on; in data systems, it will imply assigning or pointing to a memory location; or in maps, it will entail choosing a road for each particle.

3. Compute the value of the [heuristic](#PSO-heuristic) for each particle at iteration $i$. This will be explained further down.

4. Update the position vector of the particle considering the value returned by the heuristic. It is explained below too.

5. Iterate steps 3 and 4 until the goal (condition) has been achieved -though, the more iterations, the more accuracy the final output will have.

So, to summarize the steps, PSO is an iterative algorithm that initializes a swarm and its particles and then proceeds to compute the value returned by the heuristic at a certain iteration, which will update each particle's position vector until a condition is met.

<h2 id = "PSO-heuristic"> PSO's heuristic (function) <h2>