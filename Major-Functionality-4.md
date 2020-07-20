**Purpose of part 4:**

The major functionality of the commercial class is to gather the configuration information from the file, and determine which regions are the commercial zones and what these regions will need to be changed depending on the status of population, adjacency, and available workers.

**Storage**

Similar to major functionalities 2 and 3, there is a 2 dimensional arrays named region and temp. Within the region array stores all the regions from the config files where each specific region is represented by a different letter or character. Each region is stored into the 2 dimensional array as a character. In order to change a region to the correct character there are conditions and if statements within the adjacency class. Within the adjacency function there are variables for a, b, c, d, e, and f which are integers initialized to 0.

**Functionality**

There are three functions in this functionality that were called from a class. These functions are called adjacent, ChangeC, and commercial. In the adjacent function a nested for loop goes through each region from the configuration file, and uses an if statement to set the boundaries. Within these for loops an if statement checks the adjacency of cells instead of the cell itself. Within the innermost for loop there is a switch statement that goes through each adjacent cell, and increments the proper adjacent cell by one when the condition is true. This takes a cell with the "C" region and it will check which condition of adjacency is met. When each condition is met the max number of times the adjacent variable will be set to 0.
The ChangeC function has a nested for loop to go through each region from the config file with a switch case that fills the temp array with original unchanged characters given from the config file with if statements that determine if there is atleast 1 worker and atleast on Good. The commercial function uses switch statement within a nested for loop to go throught each region from the file and find each case from the temp array and switch the character in that region. At the end the ChangeC function is called.