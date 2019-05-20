### Developing with Python

#### Overview

The purpose of the main file, `polymerApp.py`, is to call functions based on user input. All function calls are stored in 
the `/modules` directory. To interface with GUI signals such as button presses, clicks, and user inputs, you should modify `polymerApp.py`. To modify current functions to control events such as simulation, graphing, and polymer analysis, you should modify files within `/modules`. 

The program's GUI is built with the free **PyQt5** module. Static UI elements were created using **QtDesigner**, and dynamic UI elements were created by functions in `/modules/generateUI`. To modify static UI elements follow these steps:

- Download and install **QtDesigner**. If you are having trouble, refer to this Stack Overflow [page](https://stackoverflow.com/questions/30222572/how-to-install-qtdesigner)

- Open `MainForm.ui` with **QtDesigner**. You can now use the designer to modify the GUI.

- To convert the '.ui' file into a usable `.py` module, save `MainForm.ui` and run the following command:

`pyuic5 Mainform.ui -o module/MainForm.py`

- This will update the already existing `MainForm.py` file in `\modules` with your changes.

You should now be able to freely modify and add to the program. Below is a breakdown of what each file does to help you understand the code base.

#### File Breakdown

- `polymerApp.py`: main file, calls on all other files/ modules

- `MainForm.ui`: opened by QtDesigner, holds static UI data

- `modules/generateUI.py`: generates dynamic UI objects (such as monomer ratio inputs)

- `modules/Polymer.py`: defines the Polymer object, which stores polymer data in form of a list

- `modules/parse.py`: parses all GUI inputs into constants which are manipulable by Python

- `modules/simulate.py`: most important file, handles Monte Carlo simulations using the Mayo-Lewis model

- `modules/analysis.py`: holds functions which analyze the simulated polymers

- `modules/graph.py`: graphs the data provided by simulations and analysis

- `modules/visualize.py`: draws an image visualization of the polymers simulated

- `modules/export.py`: exports the polymer data into a csv

- `modules/save.py`: saves and loads user inputs 

- `modules/display.py`: displays the initial screen and checks if the program is up to date

- `/static`: holds static data like icon image




