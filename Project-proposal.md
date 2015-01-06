# Project Proposal
## Jiri Brummer - 10277897

The aim of the visualization is to give the user insight in the change of bodily expression of emotion over time. The user will have acces to data of Dutch theater plays from 1600 until 1800. It is tried to reveal the embodied emotions of the different times. Moreover, the user could acces some background information of the plays.

The visualization will consist of two elemens: a line graph with the change of all (38) emotions over the total time. Because of the high density, a filter will be built in so there could be focused on some emotions of interest. Possible extra feature; a genre filter so that only the data of the plays within some genre will be used.

![](https://github.com/jiribrummer/Programmeerproject/raw/master/Images/Visualisatie%201.jpg)

The second element is a word cloud with the 38 emotions as clouds. Their size will depend on the relative frequency. There is a time bar in which the user can select a period of time of which the data will be used. Possible extra features; genre filter (same as with the line graph); a second time range which creates another word cloud which will be placed 'over' the first one to compare two time periods; a click function on the cloud, so that the body parts which have caused the emotion clicked on appear; a information window which presents background information about selected plays in the selection.

![](https://github.com/jiribrummer/Programmeerproject/raw/master/Images/Visualisatie%202.jpg)

The data is delivered by the eScience center, which performs a bigger examination to get insight in change of emotion, via text mining techniques. The goal is to create a visualization which could load in data from a txt file, so the tool can be used for data, which I do not use, as well.

There are two seperate visualizations, which can be created independently. The data of each individual play is delivered as a seperate txt file, so they must be loaded into the application and the frequencies must be calculated. Then the line graph and word cloud could be made. The selection of the time range could be made independently. Finally, when there is time left, the extra features could be created.

The visualization will be made in a html document so it could be run in a browser.

Potential problems: 
- The data is hard to load. Solution: contact provider of data so that it can be delivered in a seperate form.