# Pacman AI

<h3>Value Iteration</h3>

<B>Introduction</B>

The main routing algorithm for both offensive and defensive agents is Value Iteration. Also, the offensive and defensive agents were dynamically chosen,  based on their closeness to the nearest food.

The idea is to create a grid-map(reward-matrix) at each agent's turn based on the available parameter such as the approximate and exact position of enemies, booster-capsule, food, food-to-defend. The value iteration algorithm then provides the next action based on its analysis of optimal route in the next N step. The basic assumption is that there are N stages to go and then the value iteration processes the reward matrix for the next N steps. 

The algorithm was run for a maximum of 100 steps to ensure that the processing time doesn't exceed the maximum time limit of 1 second. It was run at each step of the agent to accommodate for changes in the parameter.

The pseudo-code of the value iteration process is given below.

<B>Pseudocode</B>

	function getValueIterationMove<rewardMatrix, start, walls<width, height>, gamma>
	    gamma = 0.9
	    V_i = Initialize as matrix<width, height> of 0s

	    for range(1, 101)
		for all points in walls:
		    if point_p not a wall:
			for point_n in neighbor of point_p:
			    V_f = max(rewardMatrix[point_p]+gamma*V_i[point_n] // P(S'/S,a) = 1
		V_i = V_f

	    return action with max(V_f)<neighbors of start>


<B>Design and implementation:</B>

The value iteration process was mainly dependent on the 2D-reward matrix and walls input to process and retrieve optimal path in the next N steps. The parameters used to set up the rewards were the location of the food, enemy agents, capsules, betweenness between enemy agents and food being defended, trap-points, and approximate enemy positions. The maze distance between food and enemy coordinates, the probability score of approximate enemy positions and betweenness scores were used as weights when setting up the rewards matrix.

The reward matrix was updated at each step and value iteration was re-run. Hence, the agent would dynamically change the next action and would not depend on previous decisions of value iteration.


<B>Analysis:</B>
The agents performed as expected and the execution time was also well under the time limit. An issue faced was some random deadlock where the agent would keep going back-and-forth on the same set of points, because of the enemy agent's movement. The only resolution to the problem was to maintain a history of enemy agent's movement and assign rewards other than the default reward value. Also, it was observed that the agent performed differently for the maze of different sizes, and which prompted us to believe that the width and height parameters should be used as a weight on the reward matrix values.