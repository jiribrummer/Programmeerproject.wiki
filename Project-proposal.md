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

### Framing the problem

The minimal viable product (MVP) should tell the message of the data: whether the expression of emotion by body language is changed over time. In order to do so, it contains the following elements.
- Line graph which a seperate line for each of the emotion labels. A filter menu is included in order to improve clearity (30 lines is too much, so you can make a selection the emotions of interest).
- A bubble cloud/ bar chart which shows the relative frequency of the different emotions of two specific time ranges, so two time periods could be compared (the user should be able to specify this ranges).

If there is time left, the following function can be added (in order of priority).
- A filter for genre
- A specification of the body parts which belong to the tagged emotion. eg. if you click on sadness, a list of body parts is shown which were tagged with that emotion.
- Details of the selected theater plays

In order to create these function I will make use of the line chart and the bubble cloud of the D3 examples. The data is delivered in TSV files, each play a different file. The aim is to create one JSON file so it can easily be loaded to the tool. The dataset should be small enough to work properly. 