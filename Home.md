Welcome to the COVID-19-italy-analysis-results wiki!

I do or did some data analysis on the basis of:
https://github.com/pcm-dpc/COVID-19

or more in particular this dataset
https://raw.githubusercontent.com/pcm-dpc/COVID-19/master/dati-province/dpc-covid19-ita-province.csv

The results base on model fitting. The model is the simple SIR model:
https://mathworld.wolfram.com/Kermack-McKendrickModel.html


and I want to share some of the results, since it seems to be possible to make some (however I dont know how) reliable results. Look at the results and decide yourself. For some provinces the fitting was not succesful (huge confidence bands) but for reasonably many I was able to get results with reasonable parameter estimates and reasonable confidence bands.

The data is interesting, because it seems that in the critical provinces we are reaching soon the (inflection) point where the rate of new infections goes back. Whenever this happens, i think it is easier to fit the comulative data, due to increased rate of recovery (S decreases noticably). Also bigger numbers (tragically) mean better fitting results.   



Better might be actually to use the second set of data that seems to also include death and recovery cases:

https://raw.githubusercontent.com/pcm-dpc/COVID-19/master/dati-regioni/dpc-covid19-ita-regioni.csv

My model includes only the simulation of cumulative case data, however with data on recovered and dead people the model fitting might result in even better precicion

i want to  express my deap regret for the people in italy and that I appreciate very much the openness of the italian officials. It seems like they are very openly sharing their experience and advice to other countries including their data, which is probably very valuable.

They are maybe 1 or 2 weeks ahead of us so it is always good to look at their data.

i personally believe that local data is the most important resource for predictions so thumbs up to italian officials sharing this data!! 

And other officials of other countries (like Germany) please make local data available as time series data.  
