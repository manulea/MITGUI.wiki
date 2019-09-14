## The fr.py code is explained here

This page details what each method is for and any conventions we used in our code.

The *landmarks* method is where the main loops are. The gesture detection calculations and gesture outputs are contained in this method.

For gesture recognition array and output:
* -1 = empty/no gesture (default value)
* 0 = open mouth
* 1 = raise eyebrows
* 2 = blink
* 3 = smile
* 4 = snarl/scrunch nose