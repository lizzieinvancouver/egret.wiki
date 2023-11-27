# EGRET takes off! Retreat 1

It would be great at the end of the week to have the following:
* [Do the small things we should do](https://github.com/lizzieinvancouver/egret/issues/7)
* Have a first pass at answering: How similar are cues between juveniles and adults? 
* Have some ideas of how bad the models will be and think on what to do about it ...
* Read up on germination models (see new drive folder) and discuss -- WEDNESDAY!
* Clean data started and in happy progress
* List of other data we may want (climate etc.)
* Look at studyID x species overlap (can we separate these effects?)

## EGRET takes off! Retreat Day 1: Morning ... questions/hypotheses/tasks

### What questions (and hypotheses) do we dream of addressing? 
Somewhat ignoring exact metrics of germination that we're talking about for now. 

1. What are the germination responses (rates/max) to environmental cues? 
* How do they vary by species? (Functional group/successional stage/biome/native vs non-native)?
* How does phylogeny (versus geography) inform germination?
2. What best facilitates germination (especially max germination)?
3. How similar are cues between juveniles and adults? 
* Hypothesis: Juveniles have `riskier' cues that adults (e.g., less chilling required).
* Hypothesis: Is variation in cues (within individual, but maybe could address at other levels) higher for juveniles?
4. Compare responses to environmental versus endogenous (hormonal/seed coating degrading etc.) cues?
5. Concept paper: Compare models of leafout vs seed germination (maybe start by just saying there's always enough water for leafout, so we compare to moisture-unlimited models for germination)?
6. Related to 1, what traits predict germinations triggers/rates?
* Seed coating
* Seed size
* Dispersal mode
* More here? 
7. How does germination vary within species across a range? What about species/population/individual variation?
8. Thinking about simulations (maybe from our results) to connect germination to fitness?
9. Concept paper: How should germination cue studies be done. ... measure fitness (but then maybe we need to scrape all the competition studies -- oy). 

### Major cues are ... 
1. cold strat
2. warm strat
3. moisture (crossed with everything?)
4. light (consider quantity and quality; with quality including photoperiod and R:FR) 
5. storage time (aka `after-ripening')

### Then we talked about models ....
* Ideally we'd fit some sort of dose response or otherwise sigmoid model to each study and allow treatments and species and (oy!) to change ... what? Rate? Max? 

But to **get started** we discussed the following:
* Extract last day of data from each study x treatment x sp x population (etc.) and fit something like: % seeds germinated ~ intercept + B1(coldstrat) + B2(days) + B3(coldstrat*days) 
* Or given that some studies are so short, maybe rate is better?
* Could also try to fit DRC to each study x treatment x sp x population (etc.) and use those values ... just to get started.

How to compare juvenile and adults?
* Use chill model (Utah/Chill portions) for germination studies! Then compare ...
* Also make germination studies like our version of forcing 
* Extract days closest to 50% germination as our comparable response variable

## Tasks!
* Phylogeny figure with number of studies for each species shown (Deirdre)
* Maps of where studies were done (Fredi) and map overlapping of where OSPREE studies were done

Visualizations!
* How many days long were experiments? (Lizzie)
* Graphs and maps of cold strat treatments 
* Graphs and maps of warm strat treatments 
* Graphs and maps of all other treatments (Deirdre) 
* Dive in on some studies see [issue 8](https://github.com/lizzieinvancouver/egret/issues/8) 