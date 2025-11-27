# odin-knights-travails

This repository presents an answer to the [Project: Knights Travails](https://www.theodinproject.com/lessons/javascript-knights-travails) - to implements a function for solving a Knights Travails problem - find the sortest path (*a* path with the least amount of squares needed to visit) for a chess knight to go from a given square to another one. 

In this implementation breadth-first search algorithm is used for visiting squares. Starting from the initial square, we can visit at most 8 squares - those can be visited in a single move. From those squares, all unvisited squares that can be visited in a single move are squares that require 2 moves to reach from initial position, and so on. `queue` data structure (JS has built-in functions for operating on an array as a queue) is used for checking available moves from the square at the top of the queue, as well as the path from the initial square to it. `visited` holds all visited squares.

The full code snippet implementing the function is presented below.
```js
function knightMoves(start, end) {
  function isValid(pos) {
    return pos[0] >= 0 && pos[0] < 8 && pos[1] >= 0 && pos[1] < 8;
  }

  const knightMoves = [
    [2, 1], [1, 2], [-1, 2], [-2, 1],
    [-2, -1], [-1, -2], [1, -2], [2, -1]
  ];

  const queue = [[start, [start]]];

  const visited = new Set();
  visited.add(start.toString());

  while (queue.length > 0) {
    const [current, path] = queue.shift();

    if (current[0] === end[0] && current[1] === end[1]) {
      console.log(`You made it in ${path.length - 1} moves! Here's your path:`);
      path.forEach(step => console.log(step));
      return path;
    }

    for (const move of knightMoves) {
      const nextPos = [current[0] + move[0], current[1] + move[1]];

      if (isValid(nextPos) && !visited.has(nextPos.toString())) {
        visited.add(nextPos.toString());
        queue.push([nextPos, [...path, nextPos]]);
      }
    }
  }

  return null;
}
```
