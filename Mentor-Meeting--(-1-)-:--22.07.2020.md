* Was there a variability across lab?
* Do keep track if night trained mice were tired already?
* Something bizarre about mouse circadian rhythm
* Learning rate -abstract quantity
* RL as a model which to fit the learning rate
* Cruder measure - performance at end-performance at start or moving window of trial chunks
* If the person handling was M/F 
* Train a regression model
* Cross-validation - training/test/validation set different regressors for different questions
* A statistically significant amount of data for learning 
* Correlations amongst different features - accidental and intended correlations - harder to interpret - say particular sex trained at night - it can have either 0,1 or 1,0 - resolve that by leaving one out and find out if the model still possible - still correlation v/s causation problem would remain
* hypothesis-driven/exploratory analyses - identifying patterns to formulated next hypotheses which can be used for the next experiment design
* Fitting a simple RL model - feature assumptions - more or less reward 
* Fixed/Flexible routine - learning rate not a good parameter for an RL agent. Because even if the task performance is the same magnitude wise, the way that memory is stored might be different and thus we might observe different patterns in task performance.
* How many were trained in fixed routine and flexible?
* This is a classification problem
* Inclusion criteria - same as above about correlation (Separate analysis both with inclusion and without)
* Detailed list what we want - with finer level of resolutions - delegating the tasks to the three of us
* Time of day as the simplest question to answer and then expand - using interactions amongst these variables and further
* Presenting the variability: model that looks at some composite measure of behavior and predict what time of day is it? performance v/s time plot - correlation studies between time/day and performance
* An oscillating performance would not fit regression or classifications model, we can instead - bin data into the morning, afternoon and evening - train a model to predict if I am in bin 1,2 or 3 Orr more number of bins which will although increase resolution in day terms but a decrease in performance terms
* Fit a Gaussian probability
* How much learning happens in a trial?
* Basic measures require you to make assumptions - make a list of assumptions and keep a track of it and try changing it and see if the results change - a good hypothesis would not qualitatively vary with method of operation
* stay consistent if someone has done this in literature and stay consistent
* A simple theoretical paradigm behind RL-:
       Simulated agent->Makes certain assumptions about the features of the stimulus based on his/her expectations of how things will be->
       Explores certain actions/responses based on trial and error-> Received feedback-> Modifies his expectations based on the feedback
