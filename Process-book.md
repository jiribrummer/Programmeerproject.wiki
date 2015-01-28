## 12-1

* Decided to store the data files is TSV format and worked on code to load in the data for the line graph

## 14-1

* Data load function implemented
* Created line graph. Now able to show one emotion over time, with the flexibility to easily select the different emotions and emotionlevels.

## 15-1

* Changed format to store data. Before, the data was loaded in and calculations were performed on original data. When performing multiple calculations, this caused troubles. Now, necessary data is extracted from original data and stored in JSON format. Calculations are performed on those data, and the orininal data stays intact and does not have to be loaded in again.
* Added function to calculate relative frequency (so first count total and later calculate percentage).

## 16-1

* All data can now be plotted in line graph. All data is stored in JSON format, so it can easily be accessed. 
* Added bullit points on line graph and made line more transparant to stress that the data is not continue, but categories over time. 

## 19-1

* Added interactive legend with colors
* Changed the calculation of the domains (was not functioning correctly). Now it calculates the domain of all data in stead of the domain of the latest data in the loop.
* Line graph now functioning. One point to improve: Y-axis should adjust automatically to the variables which are active.

## 21-1

* Added bubblegraph
* Fixed coloring
* Made it work for single year data

* next time, make it work for data of multiple years.

## 22-1

* Added wordcloud. Only hardcoded
* Bubblegraph working for multiple years. Still needs input
* Axes adjust to selected lines. However, plotted lines do not scale with changing axe. Have to change functions so that line and dots wait to be plotted after they are selected in stead of plotting beforehand and hiding the lines.

## 23-1

* Wordcloud adjusting to chosen emotion in bubble graph. 
* E-mailed eScience center with MVP for feedback
* Possible things to do:
- Line scale with axes
- Input years for bubble graph
- Design web page and add background information
- Background information
- Filter for emotionLevel

## 27-1

* Fixed scaling of the line graph. It is now working properly
* Changed wordcloud rotation. Now less rotation to improve readability

* Todo: Load new, bigger dataset to make sure it works and implement input years for bubble graphs

## 28-1

* Implementation of new dataset works. 

* Added brush to select time for bubble clouds to compare 2 periods. 
* Wordcloud responding when changing period
* Partly cleaned up code

* To do: Cleane up rest of code, use code review
* Close issues
* Clean up repository
* Fix readme file, with license
* Fix layout, including a bar which shows which periods are selected

* When time left: Include emolevels/ tooltips / background information

