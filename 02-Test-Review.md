Unit 2 - Test Review Problem

Test review problem

Adopted from Brother Macbeth’s examples.

Write a program that asks the user to enter the number of bacteria cells (whole number) and
the number of minutes to run a simulation. The bacteria cells will split causing them to double
in number every minute. For example, if you started with 5 cells, they would become 10 cells
after one minute, 20 cells after two minutes, 40 cells after three minutes, and so on. 
The program should display the total cells that will exist after the time provided. 
For example:

Enter number of starting cells: 10

Enter number of minutes: 5

Total cells: 320

You do not need to do error checking for negative number inputs. 

When you write the program, you should have at least 1 function in addition to your main (more modularization credit for creating separate functions for separate tasks).

## NOW, AS A CHALLENGE...
## Change your program to handle different fractions of cell replication.  When cancer cells divide (replicate), not all of them replicate, only a fraction do.

You must prompt the user for the fraction this time.  It should be a percent.  For example:

Enter the fraction that replicate (percent): 30

In this case, 10 cells multiplying for 5 minutes with a fraction of only 30% dividing gives you:

Total cells: 33

i.e.

1st minute total cells = 10 + 10(.30)  OR  10*(1.30) = 13

2nd minute total cells = 13 + 13(.30) …… = 16.9 (but we only count whole cells) = 16

3rd minute total cells = 16 *(1.30)    ….    = 20.8  ….                            = 20

4th minute total cells = 20 * (1.3)     …..   = 26

5th minute total cells = 26 * 1.3      …….   = 33.8 …..                            = 33

If you put 100% into the example above you’ll get the same answer as the first program.

We use integers for these calculations because we don’t count a cell that doesn’t completely divide.
If we were dealing with something that we needed to keep track of the fractions, for instance money,  we’d want to use doubles for our calculations (since something like $45,699.89 has 7 significant figures) and then manipulate our display to only show two decimal places.

Some code to get you started...

<script src="//onlinegdb.com/embed/js/HyyYsJRDM?theme=dark"></script>





