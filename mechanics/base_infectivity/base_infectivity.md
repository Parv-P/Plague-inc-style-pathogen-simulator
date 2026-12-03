# Base infectivity

this is the initial version of plague_sim, it has the infectivity loop for the final version of the simulator and a basic win condition

# EXPLAINING CODE

lines 1 - 2: they are imports, these imports are neccesary for certain lines of code

lines 4 - 7: define variables and constants that will be used to represent the population, the infected, how many are infected, and the amt of days passed

KEY TERMS FOR LINES 4 - 7:
Variables: These can change when the program is running, population, days and infected are variables here because the pathogen is simulating the spread of disease over a set of days, meaning the population will decrease and the infected will increase (and days to show days elapsed)
Constant: These stay constant and will be the same even when the program is running, infectivity is a constant here because the pathogen is not simulated to change infectivity, meaning that will be the same in the program

lines 9 - 15: defines a function for stats, takes in population, infected and days and then shows it back to you on terminal (and adds another day)

KEY TERMS FOR LINES 9 - 15:
Functions: just keywords that have a certain role, like print showing something to you on the terminal, you can even define your own functions to then use as a keyword

lines 18 - 32: has 3 lines to show the base vairables, stops for 3 seconds, and then runs a loop, the loop calculates the new infected people, makes the change and thenshows it to you using Stats, but if everyone is infected the code stops and shows you how many days it took for everyone to get infected

*`just note, you see an f before the string in every line with print that uses a variable, you might have been taught to do it like this ("hello", name), but f strings (the name of the strings with an f in front) lets you change it to this: (f"hello {name}"), way more useable, meaning its just better`*
