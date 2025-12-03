## Pop what? 
For fall 2025, we will pop up! Meaning we will stand up small teams who will accomplish large tasks. 

The teams are:
* [Team provenance](https://github.com/lizzieinvancouver/egret/milestone/1) -- Christophe, Mao, Victor
* [Team USDA](https://github.com/lizzieinvancouver/egret/milestone/2) -- Dan, Deirdre, Mao
* [Team effect sizes](https://github.com/lizzieinvancouver/egret/milestone/3) -- Lizzie, Victor

How you organize your teams and work together is up to you, so long as you make amazing project (ideally accomplish your milestone) by 3 December or sooner!

I set up milestones with a couple issues, you can add more issues!

[Go like a tiger flying through the sky!](https://www.youtube.com/watch?v=WLNMXI9-fWE)

Deadlines:
* 3 October: Assign a team leader who is responsible for keeping the team moving and reporting out
* 17 October: First report out -- on this wiki page, provide a short update on what you have done and next steps
* 7 November: Second report out -- on this wiki page, provide a short update on what you have done since 17 October next steps
* 3 December: Give a short report out at the meeting (10:30am), see [here](https://github.com/lizzieinvancouver/egret/wiki/Meeting-notes)

## Team leaders (assigned by 3 October)
* **Team provenance**: Christophe
* **Team effect sizes**: Lizzie
* **Team USDA**: Mao

## Report out 1 (17 October 2025)
#### Team USDA:

We discussed our ultimate goal for this pop-up group:
We want to investigate how similar how similar are cues (chilling) for seeds germination versus for leafout. To do this, we plan to run the similar model we used for OSPREE with USDA data (full dataset and subset data with overlapping species).

To accomplish this, here are the tasks we’ll work on before our next meeting:

* Clean and prepare relevant columns for modeling

Variables: chillDuration, germTemp, photoperiod (check data availability, we might drop this since it's less important for germination than for budburst), samples, pretreatment (we may simplify non-chilling pretreatments to a binary Y/N) (Mao)

* Adapt the OSPREE model for USDA data

Check for the parameters in the OSPREE model and adapt them for USDA, also check on how to incorporate phylogeny in the model for USDA. (Dan)

* Create visualizations for USDA data

Check on the columns we want to include in the model, decide on which columns will eventually going to the model and which columns (pretreatment) need some twists (Deirdre)


### Team Provenance
Mao and Victor discussed goals last week (I was on holidays). Here they are:
- Check decision rules, what we want in the model is chilling unit, germ duration and germ temp---in progress
- Adapt the model (first without phylogeny)---in progress
- Get a subset of data of all the studies that have species from multiple provenances---done
- Close issue #48 and clean corresponding code---in progress

We will meet next week to assign tasks to each of us. 

### Team biggest effect:

* Victor and I met last week and put our plan on [issue 95](https://github.com/lizzieinvancouver/egret/issues/95).

## Report out 2 (7 November 2025)
### Team USDA:
- Dan ran the model of forcing and chilling sensitivity for buds (OSPREE) vs. mean chilling duration and mean day temperature for the overlapping species between OSPREE and USDA, and interestingly found an inverse relationship, (i.e species with high chilling sensitivity typically have shorter stratification durations applied to seeds, and species with high forcing sensitivity typically have lower germination temperatures applied).
- Mao pruned the phylogeny tree for only the overlapping species between two dataset
- Deirdre made some visualization with for the data and checked for the data availability for different variables, see[issue 97](https://github.com/lizzieinvancouver/egret/issues/97)

https://docs.google.com/presentation/d/1hCTElY72S66N98EkvUM0tbJuo9OjQgrzi4Jr_FBg8Mc/edit?usp=sharing
### Team Provenance:
- Check decision rules, what we want in the model is chilling unit, germ duration and germ temp---Done
The subset of datasetIDstudies with multiple provenances of a given species was created and Victor adapted the decision rules to this subset of data and we "obtain 1324 lines of data, from 23 papers, with 17 different genera".
- Adapt the model (first without phylogeny)---in progress
We will meet before the next pop up when Victor is back in town and discuss this and what each of us will be responsible of. 
- Close issue #48 and clean corresponding code---pretty much done, waiting for confirmation.
https://docs.google.com/presentation/d/1Hps7In4rB_QPFDZWEC6aoDUnTfFREUfGrhNlru0cdSA/edit?usp=sharing
### Team biggest effect:
- Victor has been doing all the work on this so far, with Lizzie as a silent partner
- We're currently working through what to do when there are multiple maxes and mins
- You can see progress [in issue 95](https://github.com/lizzieinvancouver/egret/issues/95)