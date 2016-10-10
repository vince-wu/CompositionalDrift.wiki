# Introduction
This is a sample run through of Compositional Drift to clarify how the program works. If you haven't done so, take a look at the [User Manual](https://github.com/shinyxspoon/CompositionalDrift/wiki/User-Manual) to understand the basics of the program.

# Program Walkthrough

After running the .exe file, I input "3" as my monomer system of choice:

<a href="http://imgur.com/4f2h9au"><img src="http://i.imgur.com/4f2h9au.png" title="source: imgur.com" /></a>

Next, the program prompts for a number of inputs (default settings can be adjusted in the config.txt file):

<a href="http://imgur.com/56Hw0vZ"><img src="http://i.imgur.com/56Hw0vZ.png" title="source: imgur.com" /></a>

According to my inputs, each batch will consist of 1000 monomers: 400 of monomer 1, 200 of monomer 2, and 400 of monomer 3. Since the RAFT to Monomers ratio is 0.01, each polymer will be 1/0.01 = 100 monomers long, resulting in 10 polymers per simulation batch. Taking a look at relative reactivity ratios, we can see that since the 2-1 constant is 0, monomer 1 will almost never bind to monomer 2. Additionally, since the 1-3 ratio (10) is much larger than the other ratios, we expect monomer 3 to bind very often to monomer 1. We will be able to confirm this with the polymer visualization. 

What the program does per simulation is initialize the first monomer for each of the 10 strands by using initial monomer amounts as weight percentages. Monomers are then attached onto each of the ten strands: the program cycles through each chain, adding one monomer at a time, simulating the simultaneous chain propagation of RAFT polymerization. The monomer that is chosen to be appended is based on a weighted random selection, where weights are calculated based on both the monomer's reactivity with the end monomer to which it is being appended to and on the concentration of the monomer in the solution. The program will continue to grow each chain in fashion until they reach the desired length, after which the next simulation will begin with the same initial conditions. 

Let's now click "Simulate" to see if the results make sense:

<a href="http://imgur.com/sq3tfgr"><img src="http://i.imgur.com/sq3tfgr.png" title="source: imgur.com" /></a>

We're mostly going to be looking at the Polymer Visualization section, as that gives us the most intuitive idea of what's going on. Each row represents one polymer and each colored square represents a monomer (you will notice that rows are 100 squares long - the exact length of each polymer chain). If we use the legend and remember the coefficients we inputted earlier, we should expect to see that Monomer 1 (blue) should almost never be right after Monomer 2 (green). And indeed, only at the very end (the program forces polymers to be grown to the expected length) do we see a blue square appearing after a green square. Additionally, we expect based on the large 1-3 constant that Monomer 3 (orange) appears very frequently after Monomer 1 (blue). With a quick inspection, we can confirm that this indeed is the case. 

Now for a look at the graph. We notice that monomers 1 and 3 have average occurrences of around 4, while monomer 2 has an average occurrence of around 2. This is expected since the y-axis is normalized to the number of simulations. In each simulation, there are 10 polymer chains being formed. Since monomers 1 and 3 account for 40% of the starting monomer pool and polymer 2 accounts only for 20%, the observed values of 4, 2 and 4 monomer occurrences for monomers 1,2 and 3 makes sense. 

The program also has an option to graph by the percentage of each monomer remaining. This serves as an accurate graph of the relative concentration of each monomer as a function of the reaction coordinate due to the fact that we are simulating RAFT polymerization:

<a href="http://imgur.com/1oDXyJ1"><img src="http://i.imgur.com/1oDXyJ1.png" title="source: imgur.com" /></a>

One final thing: if you want to graph the raw data yourself, the polymer array output is found in the polymerArray.txt file, which should be in the program's home directory. Each polymer is surrounded by square brackets '[]':

<a href="http://imgur.com/JrDh1t8"><img src="http://i.imgur.com/JrDh1t8.png" title="source: imgur.com" /></a>

We're now done! Hopefully this tutorial helps you understand more of how Compositional Drift works. If you have any further questions, make sure to check out the other documentations available on the wiki! 