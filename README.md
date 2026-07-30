# Lab Work 2: Algorithm Development with Google Blockly

This project is a laboratory work for the "Computer Technologies and Programming" course.

## Description

The lab covers developing algorithms using the Google Blockly visual programming tool. The task is to solve all 10 levels of the maze puzzle at [blockly-games.appspot.com/maze](https://blockly-games.appspot.com/maze?lang=en).

## Maze Solver Algorithm

The following algorithm was used to solve the maze:

1. Start moving from the initial cell
2. If the path forward is free — move forward
3. If the path forward is blocked — check if there is a path to the left
4. If there is a path to the left — turn left and move forward
5. If there is no path to the left — check the path to the right
6. If there is a path to the right — turn right and move forward
7. If all directions are blocked — return to the previous step and repeat the check
8. Continue until the exit cell is reached

## Solutions

All 10 levels were completed successfully.

<table>
<tr>
<td><strong>Level 1</strong></td>
<td><img src="assets/level1.png" width="400"></td>
<td>

```js
moveForward();
moveForward();
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 2</strong></td>
<td><img src="assets/level2.png" width="400"></td>
<td>

```js
moveForward();
turnRight();
moveForward();
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 3</strong></td>
<td><img src="assets/level3.png" width="400"></td>
<td>

```js
while (notDone()) {
  moveForward();
}
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 4</strong></td>
<td><img src="assets/level4.png" width="400"></td>
<td>

```js
while (notDone()) {
  moveForward();
  turnRight();
  moveForward();
}
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 5</strong></td>
<td><img src="assets/level5.png" width="400"></td>
<td>

```js
moveForward();
moveForward();
turnRight();
while (notDone()) {
  moveForward();
}
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 6</strong></td>
<td><img src="assets/level6.png" width="400"></td>
<td>

```js
while (notDone()) {
  turnLeft();
  moveForward();
}
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 7</strong></td>
<td><img src="assets/level7.png" width="400"></td>
<td>

```js
while (notDone()) {
  if (isPathForward()) {
    moveForward();
  }
  if (isPathLeft()) {
    turnLeft();
    moveForward();
  }
}
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 8</strong></td>
<td><img src="assets/level8.png" width="400"></td>
<td>

```js
while (notDone()) {
  if (isPathForward()) {
    moveForward();
  }
  if (isPathLeft()) {
    turnLeft();
  }
  if (isPathRight()) {
    turnRight();
  }
}
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 9</strong></td>
<td><img src="assets/level9.png" width="400"></td>
<td>

```js
while (notDone()) {
  if (isPathForward()) {
    moveForward();
  } else if (isPathLeft()) {
    turnLeft();
  } else {
    turnRight();
  }
}
```

</td>
</tr>
</table>

<table>
<tr>
<td><strong>Level 10</strong></td>
<td><img src="assets/level10.png" width="400"></td>
<td>

```js
while (notDone()) {
  if (isPathForward()) {
    moveForward();
  } else if (isPathLeft()) {
    turnLeft();
    moveForward();
  } else {
    turnRight();
    moveForward();
  }
}
```

</td>
</tr>
</table>

## Contributing

Contributions are welcome and appreciated! Here's how you can contribute:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing coding style.

## License

This project is licensed under the CSSM Unlimited License v2.0 (CSSM-ULv2). See the [LICENSE](LICENSE) file for details.
