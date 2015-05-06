# Introduction
For this assignment, our group decided to think of novel ways to visualize weather data. The reason why we chose this is because all of us have limited coding backgrounds and are all D3 novices. Our rationale was if we chose a data set with a small number of "moving parts" it would facilitate learning D3 more. We realize this visualization isn't the most novel or compelling, but we thought it would be a good first step towards learning interactive visualizations.

The initial plan was to allow the users to compare U.S. national weather data for 2013 and 2014 on two separate maps side by side. The user would be able to toggle between three main categories of data, which would be depicted on a choropleth map. The categories would be average daily temperature, max daily wind speed, and total daily precipitation. The user would also be able to mouse over each state to look up data for all the main toggle categories, plus additional information. Such as the maximum and minimum temperature, sunrise and sunset, or max wind speed direction. At the bottom of the display would be a brush allowing the user to toggle the data to a particular day.

![The initial visual display](http://i.imgur.com/oy6KrhN.jpg)

# Data Source and Transformation
At the suggestion of a colleague earning his PhD in Atmospheric Science at the University of Utah, we obtained our data from the [National Oceanic and Atmospheric Administration's (NOAA) National Centers for Environmental Information (NCEI).](https://www.ncdc.noaa.gov/)
