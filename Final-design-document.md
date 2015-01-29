## Final Design Document

### Data
The data is not anymore delivered in seperate txt files for each play, but 1 big file. Moreover there is a file for the background informormation of each play (including year) and a for for the emotionlabels. These files are all loaded with a queue function, which means the functions wait to execute before the data is loaded. 

### Line graph 

The line graph is more or less what a proposed to make. In the legend on the right you can easily select the emotions of your interest and look how their relative frequency changed over time. The axes scale automatically when emotions are selected/ deselected. Because of the high number of different emotions, it was quite hard to select a good set of colors. I found a set of 40 different colors, which I used. But because of the nominal scale of the data, I wouldn't think it would be a big problem, as you can also see in the legend which emotions are selected by the underline. 

![Line graph](https://raw.githubusercontent.com/jiribrummer/Programmeerproject/master/Doc/Line.PNG)

### Bubble graphs

The bubble clouds could best be used to answer the question whether emotion expression has changed over time. As we have little time points, the line graph does't say too much. It is more an exploratory tool. With the bubble graph you can select 2 time periods, for example 1600-1650 and 1750-1800, and see in one graph how all emotions differ. With the sliders above the graphs, the time periods could be changed. Which periods are selected, is presented above the graphs.

![Bubble clouds](https://raw.githubusercontent.com/jiribrummer/Programmeerproject/master/Doc/Bubble.PNG)

### Word clouds

When you click on a bubble, so 1 emotion, bewlow the graph appears a wordcloud with the words the emotions are tagged by. So if you click on anger, all words which were tagged with anger appear. In this way you can compare for exemple whether the expression of anger is different in different time periods.

![Word clouds](https://raw.githubusercontent.com/jiribrummer/Programmeerproject/master/Doc/Words.PNG)

### Emolabel filter

In the proposal I was thinking of a filter for genre. This appeared to be a bad idea, as this would reduce the data points. As mentioned before, I am already quite short on those. So I decided to implement another filter. The data is also tagged on a emotionlevel. This could be for example that an emotion was expressed by a body part. With the filter you can adjust the data you use for the graphs. Moreover, in the picture you can see that above every element a short explanation is written.

![Filter for Emolevel](https://raw.githubusercontent.com/jiribrummer/Programmeerproject/master/Doc/Filter.PNG)

### Home page

Finally, I implemented a frame so that it looks more like a website. There is a homepage with some background information and from there you can go to the visualization.

![Homepage](https://raw.githubusercontent.com/jiribrummer/Programmeerproject/master/Doc/Home.PNG)
