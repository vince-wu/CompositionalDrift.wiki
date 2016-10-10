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

<a href="http://imgur.com/6M1Qvl4"><img src="http://i.imgur.com/6M1Qvl4.png" title="source: imgur.com" /></a>

