# **Introduction**

This page will guide you through how to use Compositional Drift and go over advanced details and troubleshooting for common problems. For further information, check out the FAQ page or contact me through github at ShinyxSpoon.

# **How to Use Compositional Drift**

## Download and Installation #

Download the correct zip file for your system [here](https://github.com/shinyxspoon/CompositionalDrift/releases/tag/v1.2-beta). Extract the file and make sure both a config.txt and a compositionaldrift.exe exist in the folder. Double click the .exe to run the program.

## How to use the program

When the program first runs, you will be prompted to enter the number of unique monomers. The program can perform simulations up to a 7-monomer system. After you click "enter", the program will prompt you to enter several more inputs about the system before it can perform a simulation:

- **Number of simulations:** this is the number of times the program will simulate a pool of starting monomers
- **Number of polymers to show:** this is the number of polymers the program will visualize when it finished performing the simulation (1-12 rows)
- **Graph Monomer Occurrences:** Selecting this option will graph the average number of occurrences of each unique monomer per simulation batch as a function of the reaction coordinate
- **Graph Percentage Monomer:** Selecting this option will graph the average percentage of the each unique monomer remaining as a function of the reaction coordinate
- **Total Starting Monomers:** this sets the size of each pool of monomers to be simulated; the starting number of each unique monomer is calculated using this number in addition to monomer ratios
- **RAFT to Monomers Ratio:** The stoichiometric ratio of RAFT agent to total monomers; this decides the length of each polymer
- **Monomer X Ratio:** These are weight ratios which determine the initial amount of each unique monomer; they do not have to add up to 100
- **Constants:** These are the relative reactivity coefficients of each unique monomer to one another. For example, if the 2-1 constant is 0, that means monomer 1 has no chance of binding to monomer 2. It is important to note that these values are relative to one another.

Once you have filled in all inputs, press "Simulate" to run the simulation. The program will randomly calculate polymer compositions based on input values, graph them, and display a visualization. It will also output the polymers synthesized represented as an array of numbers into a text file called polymerArray. You can test different inputs by simply changing the values and pressing "Simulate" again. If you want to change the number of unique monomers in the system, press "Back". A sample run through of the program to better understand how it works is provided here. 
- Note: pressing "Simulate" recalculates the polymer compositions from scratch (even if you did change anything), and write over the polymerArray.txt file. If you need the file remember to save it somewhere else first before pressing "Simulate" again!




