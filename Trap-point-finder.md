# Pacman AI

<h3>Trap-point finder</h3>


This is one of the niche algorithms which was implemented to find points which have only one way back to safe zone. It will also include points which meet the condition in a specific part of the maze.

The idea is to select all the points in the maze which are not walls. Set them as walls one at a time, after which, attempt to find the shortest paths from each of its neighbors to a point in the safe zone. If there are less than 2 such paths, then it means that there are at most 1 path to the safe zone. This means that if the enemy Ghost is chasing the Pacman and the Pacman enters into an area with trap points. There are high chances that it won't find a way out to safety.

<B>Pseudocode</B>

	trap_points = list()

	for p in  points which are not walls in maze:
		count_path = 0
		for each neighbor of p:
			if path from neighbor to safe zone:
				count_path+=1

		if count_path <2
			add to trap_points

	return trap_points

<B>Analysis:</B>

The logic was applied in value iteration, to make the offensive agent avoid trap points if the enemy ghost was chasing it. It worked as intended in the actual program and the Pacman was difficult to be killed by only 1 enemy Ghost. It required the combined effort of 2 enemy agents to bring down the offensive agent in general. On the negative side, in small maps with lots of food in trap points, it would keep avoiding the food in trap zones if the enemy was chasing it and the agent falls into a loop with enemy agent tailing it, without attempting to eat food.