It's time to dive in on EGRET cleaning (get it, it's like a bird diving?)! This document is an overview of how we want to do things and should be updated as we adjust on best practices.

## Where do we organize cleaning files? 

Most cleaning files belong in analyses/cleaning. The main file we will source all other files is: `cleanAll.R` You will be assigned a cleaning task and (likely) an associated R cleaning file. Most files clean one column. 

We aim for TWO levels of cleaning:
1. Clean the column to the way everyone wants it: clean up typos and errors, but leave it as character format. You can change the entries in the column for this.
2. You make a new column based on the column of cleaning that makes some decisions (for example, you take the mean of a range given or you make it numeric). For the renaming: use camel case (so column `germ.temp` would be cleaned as in 1. and then a new column `germTemp`)

How to clean is a decision process! There's no right or wrong way, but there is likely a BEST way for our design and hypotheses, so you'll need to bring your questions on how to clean to us (see below). 

## How we will do things ...
* Use camel case (first word starts with lowercase, words after start with capital). 
* main dataframe is called d ... 
* Use base R when possible! 
* Use the file naming given and always RUN your code before you commit it (and commit every day). 
* Add your name and when you started on it towards the top of the file if you are currently in charge of the file. If your starter file has code, feel free to add/delete/move the code to make the file maximally organized and easy to read.
* Comment your code well! So others can understand it.  

## Parsing down the data into more common groups and/or continuous data:
* For numerical data, Take the mean (in your new column) for ranges and continuous values that have error -- **but tell us if you think this is not a good approach**! It may not be if we are losing too much important information. 
* For categorical data, you likely will need help on how to parse it down. 
* As you work on this, you should probably get estimates of how often you see certain types of entries etc. (for example, [there is one already for respvar](https://github.com/lizzieinvancouver/egret/issues/10)). This will help us decide how to decide how to clean things. 

## Column naming conventions 
* New corrected columns have camel case in their names (except for one word columns, like chemical which becomes chemicalCor) 
* Camelcase means cleaned (corrected)
* Add 'Gen' for when you are way simplifying down a variety of things (e.g., making all the different types of scarification into `chemical' or `mechanical') 
* Add `Spe' for when you are changing the data by grouping things (but groups are finer than Gen)
* Side note: We unfortunately did not exactly follow this convention for cleaning latitude and longitude so the original columns include cases where we found the lat long based on grabbing lat long from the internet etc. for the location where they said they collected seeds. 

## How to get help.

1. Ask your question on a git issue. We have an overview [issue](https://github.com/lizzieinvancouver/egret/issues/14) and you may want to set up your own NEW issue (for example, [there is one already for respvar](https://github.com/lizzieinvancouver/egret/issues/10))
2. Ask at lab meeting!

[Link to repo we cleaned a while ago: OSPREE](https://github.com/lizzieinvancouver/ospree/tree/master/analyses/cleaning)