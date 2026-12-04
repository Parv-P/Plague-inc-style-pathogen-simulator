# Base countries

The project now has two countries, each with their own populations, but it has 3 programs running now, and it will look weird looking at them, so i will go over all programs so you know whats going on

# EXPLAINING NEW CLASSES AND CHANGES

Starting off with PSV3_Pathogen:

It has the old pathogen code and a new `__init__` thing, the thing allows the program to collect all it needs to act as if the class is part of the main program by collecting everything it needs and sending them to self (self is essentially just the program storing variables that any function can call on, just needs self) 

and for the other two, they hold the code for infections and deaths, just here now to make the other code look cleaner

and next PSV3_Countries:

AND LOOK YOU CAN IMPORT CLASSES FROM YOUR FILES LOOK AT THAT

but being serious its an initiate function and two other functions

the two functions are pathogen processes (essentially the pathogen being a pathogen) and a weird pathogen spread here function, the weird pathogen spread here function is essentially the program infecting a few people for when the pathogen spreads to the country

and there is another class, all countries, has everything required for the countries: spread (rolls for a 1 in 20 chance of the pathogen spreading, then picks a random country, uses the spread function to make the pathogen spread to the other country, update is using the pathogen processes function on every country, print total which works like the old stats function, and a store total function which stores the total instead of printing it

and finally the main program, it uses the new classes, stats chopped in half, pathogen processes one line

*`if you dont know what is going on, go check out base_infectivity then base_lethality to get context`*
