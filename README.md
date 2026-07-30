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

All 10 levels were completed successfully. See the screenshots in the `assets/` folder for reference.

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
