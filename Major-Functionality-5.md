**Purpose of part 5 (Pollution):**

The purpose of the Pollution class is to take in the industrial region from the given configuration files, and turn the changed industrial characters to the according integers. The class also implements a decrementing function to decrease adjacent cells (from the current cell) to spread the pollution to the according cells, which will cause a decrease of one less unit of pollution per cell away from the source.

**Storage:**

The pollution class uses a 2 dimensional array called 'region,' which contains the industrial region of characters (a, b, c, d, e, f). The pollution class creates another 2 dimensional array called 'hey,' which is the array 'region' transformed into just integers (1, 2, 3, 4, 5). The integer variable called 's' will decrement the according values, and replace the original region that has been set in the array 'hey.'

**Functionality:**

The pollution class contains the functions decrem and pollution. The pollution class uses a nested for loop to read all the character or regions in the array 'region.' Then for each region in the region array, there is a switch case that only looks at the character in the industrial region and switches the character in the industrial region with the according integer. After switching all the characters in the industrial region, the 2 dimensional array 'hey' is populated with the proper integers.
After the pollution class has populated the 'hey' array, the decrem function is called. The decrem function goes into a nested for loop to go through all the regions in the 2 dimension array 'hey,' and decreases the the cells around the current region.