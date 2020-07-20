**Purpose**

The purpose of this functionality is to output the final information regarding the program and to prompt input from the user for the coordinates of some rectangular region to analyze more closely.

**Storage**

Within the analysis function stores 2 2-dimensional arrays named "hey" and "region". Within the function stores variables for x, y, h, and k. These four variables are all integer variables that will store the user input regarding coordinates for the rectangular region of . There are also variables stored for each zone which are "res" for "Resident", "ind" for "Industrial", "com" for "Commercial", and "pol" for "Pollution". Each of these variables are all integer variables that are initialized to 0.

**Functionality**

Within this functionality there is only one function called "analysis". Within this function a nested for loop is created to loop through the regions. Within the innermost part of the for loop there is a switch statement for if a case is "a", "b", "d", "e", "f", "q", "w", "y", "u", "v", "1", "2", "3", "4", and "5". Depending on the validity of each case the variables for industrial, commercial, and residential, will be incremented by number that also depends on the validity of each case.
Below the first for loop the program outputs the current information for residential, industrial, and commercial, along with the total population and pollution of the region. After this is output to console the variables for res, ind, com, and pol are initialized to 0. The program will now prompt the input of the diagonal corners of the area the user wishes to have more information on.
Another nested for loop with a switch case is then created that loops through the region and increments the variables of each zone depending on the validity of a case. The program the outputs the information of the desired coordinates that were requested by the user.