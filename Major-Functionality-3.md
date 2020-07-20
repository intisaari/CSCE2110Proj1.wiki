**Purpose**

The major functionality of the industrial class is to gather the configuration information from the file, and determine which regions are the industrial zones and what these regions will need to be changed to depending on the status of population, adjacency, and available workers.

**Storage**

Similar to major functionality 2, a 2 dimensional array named 'region' is used to store all the regions from each of the config files where each specific region is represented by a different letter or character. Each region is stored into the 2 dimensional array as a character. In the adjacency set, in order to change a region to the correct character there are conditions and if statements within the adjacency class. Within the adjacency class there are variables for a, b, c, d, e, and f which are integers initialized to 0. There is another 2 dimensional array called temp, which represents the given cells from the config files.

**Functionality**

There are three functions in this functionality that were called from a class
These functions are called adjacentI, Industrial, and ChangeI. In the adjacent function a nested for loop goes through each region from the configuration file, and uses an if statement to set the boundaries. Within these for loops an if statement checks the adjacency of cells instead of the cell itself. Within the innermost for loop there is a switch statement that goes through each adjacent cell, and increments the proper adjacent by one when the condition is true. This takes a cell with the I region and it will check which condition of adjacency is met(based on the adjacency variable). When each condition is met the max number of times the adjacent variable will be set to 0.
The ChangeI function has a nested for loop to go through each region from the config file with a switch case that fills the temp array with the original/unchanged characters given from the config file.
The Industrial function uses switch statement within a nested for loop to go through each region from the config file, and find's each case from the temp array and switches the character in that region. At the end change function is called.