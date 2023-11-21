Progress so far:
So far, I’m pretty on track with my proposed timeline. First, I have defined my project scope and set up my environment. Next, I imported my dataset, the streamflow.csv data recommended in the overview, and spent some time exploring the data. I looked at the variables, looked for missing values, tried to notice general trends, etc. Finally, and most recently I’ve been working on aggregating the data into necessary time intervals.
Streamflow dataset: https://yong-zhuang.github.io/gvsu-cis635/_downloads/ac180a42f06404d9ccbdcd704750ff8e/streamflow.csv

Challenges:
I would say that the biggest challenge I encountered so far was figuring out how to appropriately scale and aggregate the data. The dataset scales over 40-50 years, so when I attempted to ‘echo’ the data to try and find patterns, it was difficult to actually predict a good amount of time to lag the data by. I have currently decided to address this issue by aggregating the streamflow based on the yearly mean, which gives me a more constant streamflow that can hopefully be better utilized. 
Finally, I also recently realized that the streamflow data has some dates filled in with ‘#######’ rather than an actual date, and I didn’t detect this as missing data because there is technically a value there, this problem hasn’t yet been resolved but is one of my next steps to deal with.

Next Steps:
	So my remaining steps in the project are to firstly resolve my issue with missing data. Once that’s complete I’ll need to find one or more models for regression analysis and separate the data into a training and testing set to train the model. Afterwards, I want to test the various models, potentially compare them to a baseline model, and then figure out an appropriate way to visualize the data to reach some amount of confidence in a conclusion. I don’t foresee any difficult challenges, though researching and making different models may be tedious or difficult, and require a bulk of the remaining time.
