This serves as a log for our experiments-- we can easily keep track of the what we're working on to easily track what methods are worth pursuing further.

***
_**11/23/2017**_

Currently working on a crude neural net that can classify what year a song was released. This implementation is run on the simplified dataset focused on year classification (see the home page to download and use this dataset). Only getting 7.5% accuracy so far, with 10000 training examples and 1000 test examples. Network archiecture has 4 hidden layers, each with 100 nodes. Alpha = 0.001.

We can likely tune these hyperparameters on a cross validation set to see if we get an increase in performance. Neural nets perform better with more data, but using more data significantly slows down training, so there is a trade off between how many examples we train on and how long the model takes to train. If we want to use a GPU enabled system, we might need to look at other libraries for our implementation (see resources & documentation page)

It would be helpful if we could explore the data a bit further and try other experiments with various algorithms-- if we could get started with clustering songs and identifying artists within clusters, that would be cool. 


