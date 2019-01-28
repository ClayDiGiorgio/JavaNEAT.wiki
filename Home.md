# Anatomy of the Program 

**Note:** as the program runs, you will see the display flicker. This is normal. I created it this way so that the algorithm can run as close to max speed as possible. If you want to get rid of the flicker, please set the number next to the play button higher.

For this explanation, I will assume that the reader has a basic understanding of genetic algorithms. This program was designed for developers who want to use them, specifically the NEAT algorithm.

## Main Window

![](images/Screenshot%20from%202019-01-26%2012-44-57.png)

Here we see the main view. This view is fully customizable by editing the DrawablePopulation.java source file found in the neatDraw package. Below, I will describe the window's default state.

### Menu Bar

The menu bar is found along the top of the window, and is home to the key controls. The _Refresh Display_ button will redraw the window in the event it encounters an error. This will be very clear, as one or more rectangular sections of the window will be filled with a solid light red color. The _Parameters_ button launches the Parameters Window, as described below. The &#9654; or _Play_ button will start the simulation, and will become a ❚❚ or _Pause_ button while the simulation is running. If the user would like to slow down the simulation, enter a larger number in the text field to the right of this button. The higher the number, the slower the simulation will run. Next is the ❚&#9654; or _Iterate_ button. This will advance the simulation by one generation if it is currently paused. Finally is the generation counter. This will display what generation the simulation is currently on.

### Population Display

The main view of this window is known as the _Population Display_. It is the large grid of colorful tiles that bumps up against the right side of the window. It displays the entire current population, each in the color that was assigned to its species. The user may click on any genome displayed to view it in the Select Genome Window, which is described below.

The genomes are ordered left to right, top to bottom, by fitness.

### Species' Populations Graph

Just below the _Population Display_ is the _Species' Populations Graph_. This graph displays how the population size of each species has changed over time, where time (in generations) is on the X axis, and population size is represented by area. 

We can see in the above image that at the very start of the simulation, every individual was part of the blue species. As time went on, the size of the blue species' population gradually dwindled until about generation 40, when the blue species went extinct. We can also see that 3 generations ago, a new species, dark magenta, emerged. 

This graph is extremely helpful for fine tuning the species differentiation parameters. It allows the user to see how many species are existing at a given time and how long species tend to last, before going extinct, with a quick glance. 

### Best Genome of All Time Tracker

The view in the top left of the program is known as the _Best Genome of All Time Tracker_. As you can imagine, it records the genome with the highest raw fitness score that has been seen so far. It displays the genome's raw fitness (in scientific notation), how much it improved over the previous best genome, how long ago this genome was found, and a graphical representation of the genome. The user can click on this view to examine the recorded genome in the Select Genome Window.

### Best Fitness Over Time Line Graph

Below the _Best Genome of All Time Tracker_ is the _Best Fitness Over Time Line Graph_. This is a simple line graph showing the raw fitness of the best genome on the vertical axis and time (in generations) on the horizontal axis.

### Species List

This is the list found below the _Best Fitness Over Time Line Graph_. This is a scroll-able list with one entry for every species that currently exists. Every entry has a vertical rectangle - filled in with the respective species' color - and a list of numerical information: the raw fitness of the species' most fit member ever found, the number of individuals that are part of this species (the species' population), the raw fitness of the species' most fit member currently alive, the species' fitness multiplier, and the species' mutation multiplier. On the very right edge of this view, you can see the scrollbar. 

When a species' entry is clicked, it brings up the species' representative in the Select Genome Window.

## Parameters Window

![](images/Screenshot%20from%202019-01-26%2012-39-43.png)

This is the Parameters Window, accessed by clicking on the parameters button from the main window. From this window, the user can change any parameters defined in the Constants.java file. This works even without restarting the algorithm. 

***This window is the biggest advantage to using this program.***

## Select Genome Window

![](images/Screenshot%20from%202019-01-26%2012-42-45.png)

This is the Select Genome Window. It will allow the user to examine a particular genome in greater detail. Along the top are the control buttons for this window. First is the _Compare to_ button, which allows the user to compare the main genome being viewed to another genome. When the user clicks this button, the Select Genome Window will close, allowing the user to select another genome from any view (not just the _Population_ view).  

![](images/Screenshot%20from%202019-01-26%2012-43-00.png)

The window will then reappear with the newly selected genome displayed smaller, on the bottom of the window. Also now displayed is the delta equation. Having the whole equation displayed (rather than just the delta value alone) will allow the user to more finely tune the C1, C2, and C3 values.

If the user wants to return the Select Genome Window to a single-genome view, simply click the _Clear compare genome_ button.

![](images/Screenshot%20from%202019-01-26%2012-43-08.png)

Next, the _Toggle weights_ button will disable the connection weights from being displayed. This allows for a less cluttered view of the genome.

![](images/Screenshot%20from%202019-01-26%2012-43-33.png)

Finally, the most important button of all, the _Print code for this genome_ button. This button will print a block of code to the console that will construct an identical clone of the currently viewed genome.