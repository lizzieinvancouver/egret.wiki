# EGRET check-ins!

## 4 November 2026 (not sure where are 14-21 Oct. ones)

* Deirdre is SAD. She got way more divergences with Mike's code. It could be phylogeny, if she didnt' adapt the cov. matrix.
We think we should take a step back and check whether the previous model indexing was actually wrong. Maybe adding some print statements would help? It shouldn't be too difficult to check what Stan is doing and check whether the indices match...
* Ken has no update but we love Ken
* Mao: did some prior checks on the "USDA :handshake: EGRET" model, but no plots to show. Ran the model, and the plot we looked at showed no evidence of prior _vs_ posterior tension except for intercept-related parameters. She didn't have the same init. issue as Christophe... but then we checked an  the model was weirdly initialized at 0 for most parameters! So she will run the model again with different priors and defult initialization
* Victor: Christophe issue is due to high value of some covariates. If you change the unit from week to month to avoid the initialization to fail, it solves the problem. If we want to keep unit of week, we could just initialize from the prior (I think it makes total sense, especially if Christophe did a proper prior predictive check). + There are stuff happening on Discord, I'm hoping to fix the ridge one day

## Upcoming check-ins (10:30am PT)
Starting 1 November I think there are **only TWO hours between ET and Vancouver PT** since BC is giving up on DST. 

* 14 October 
* 21 October
* 4 November (Lizzie is away)
* 18 November
* 2 December
* 16 December

## Retreat! 30 September to 2 October 2026 with special guest star, Rubén

## Morning meeting: 30 September 
**Deirdre** 
- is working on ERA-5 Land data -- see issues 82 and 106 for updates 
- and the seedCues model (see note below for Dan to help on this) 

**Dan**: What is our soil moisture threshold for chilling? (New issue #118)

**Lizzie:** tried to pass off a task to Dan but it has been passed back. 

**Christophe** (issue 117) 
- Working on when seeds disperse (fail on seed drop data from books, 117)
- See issue for updates from today 

**Ken** is working on storage/stratification and going through his decision rules

**Mao** is working biggest effect size (scarification) 
- She ran a model! She is going to update the issue (95) and then plot more of the model output and change to logistic regression. 

**Victor** is working on germination model (103, see updates in issue)


## Next check-ins
* 26 August at 11am PT (2pm ET)
* 9 September at 10:30am PT (1:30 ET) 
* 23 September at 10:30am PT (1:30 ET) 

## 11-12 August 2026 -- mini on-campus retreat

### What did people do?
* We're trying to write up and close out methods on #51 (provenance, Christophe) and #97 (USDA and OSPREE, Mao).
* Ken is working on #115 (storage vs strat)
* Biggest effect: #91 -- Lizzie (slower partner) and Mao
* Christophe reviewed Michigan books and is working on #113. 
* Deirdre is working on merging fully the egret/usda and ospree models (#108) and 
#82 (ERA-5 data pulling)
* Victor is working on `A more 'generative' model of seed germination' (#103) and see also Discord post!

### There was issue closing!
Closed: 54, 91, 52, 112 before the retreat!

Closed by Lizzie at the retreat: 
* #28 (clean percent response variables down to one (or two) values as needed (includes time course plots)
* #33 (decide on our main response variables!)
* #38 (clean up colnames universally!

Closed by Victor! #92 (Abundant-0s model)

Some Lizzie thought could be closed, maybe, but by Victor:
#90 (retrodictive check); #94 (Visual inspection, before modeling)

Some Lizzie thought could be closed, maybe, but by Christophe:
#105 and #107

## 22 July 2026
* Deirdre is waiting on the Copernicus server for data; it's slow so she would like a new task
* Mao is done visualizing the model and needs a new task
* Christophe is done with the provenance model and needs a new task
* Ken could use a more data related task
* Lizzie needs to finish her task 

After the meeting Lizzie went through issues....
* First, we could probably go through all the issues and close some together (and Victor could probably close some alone or with someone)
* For new tasks, Deirdre is tracking down the budseed model work and following up; I also asked her about #112
* For new tasks, Christophe is writing up methods/results for provenance model and I asked about #51 and I asked for help on #113
* For Mao, I think she could work up methods for USDA EGRET model (mentioned in issue #97) and I asked her about #54, #91, #52 ... and then maybe she could return to helping me on #95 which I will work on also!
* For Ken, new issue #115 (storage vs strat)


## 8 July 2026
* Mao worked on retrodictive checks on the seed bud model
* Deirdre got access to Midge again and will check the model output soon
* Ken worked on which treatment has the biggest effect 
* Victor worked on multi species model and still runs into HMC geometry issues. The retrodictive checks are the same though
* Christophe met with Mao, but didn't update the retrodictive checks yet

## 17th June

* Victor is working on multispecies model
* Ken is working on 'what has the largest effect'
* Christophe and Mao should discuss together about retrodictions (logit etc.)
* Deirdre has downloaded soil temp. data, will then check soil moisture
* Dan doesn't need tasks
* Lizzie is looking maps, we might need to build our own SDMs

## In-person on 3 June 2026
* Ken found some crazy maps, and we only have 136 species... we should check what is missing
* Christophe and Mao are plotting the beta model, we're giving up on Mike's f(x) for now ... 
* Victor's model looks promising
* Lizzie has failed to scrape data (even with AI assistance) but Ken gave her a hint so she will try again

## Virtual!  13 May 2026 here (next in-person is 3 June at 10am PDT)
* Christophe: I finalized some retrodictive checks for the [provenance model](https://github.com/lizzieinvancouver/egret/issues/107)
* Ken: Made species richness figures


## Mini-retreat! Day 2: 28 April 2026 morning meeting

- Discussing when to start climate affecting seeds; Dan mentioned that winter annuals germinate in the fall (Dan will update the issue) 
- We also talked about Victor's model [I put notes here](https://github.com/lizzieinvancouver/egret/issues/111)
- And the budseed model! It's cool. Deirdre will see how it compares to OSPREE. 

## Mini-retreat! Day 1: 27 April 2026
* Lizzie got some distribution maps (for about 200K species); Ken will help grab the species we have in EGRET/USDA
* Deirdre feels out of the loop; she worked on the methods and will now help Mao with ...
* Visualizing and understanding the new USDAEGRET model results! (Plots with lines and uncertainty and predictions, and check the species with weird predictions)
* Christophe is working on retrodictive checks for the provenance model
* Victor is working on model for EGRET, starting with no predictors other than time ... based on this Lizzie suggests a new concept paper: __The end is not nigh! New suggestions for germination studies__ (first, let them run for more than 30 d)


## 15 April 2026 (Lizzie not available)

* Christophe updated methods/results for the provenance project
* Mao ran the EGRET feat. USDA model again, after correcting the error identified two weeks ago (both datasets were not on the same scale)

Tasks before mini-retreat:
* Victor plans to run stuff before the retreat so we can discuss results (+ check some weird datasets he has discarded)
* Deirdre will help Christophe outlining/writing the general methods of EGRET
* Christophe will add some stuff about the model in the provenance methods (what are the parameters?, how are they partially pooled?)
* Christophe will make more provenance figures: one to compare scales of both populaton models (sigma_species vs sigma_provenance), and some retrodictive checks to see whether the species- and provenance-specific parameters we obtain make sense (maybe compare two different species with different response to forcing and chilling, including one with some provenance effect?)
* Mao will add more figures to the EGRET feat. USDA project, including some carefully designed retrodictive checks that will help us interpreting the results during the mini-retreat

* Dan, Lizzie, do you need tasks?

## 1 April 2026 (Lizzie and Dan not present)

* Christophe has worked on the methods/results (for provenance stuff). He is almost done
* Mao has worked on the USDA vs EGRET project. She found that some response valus are between 0 and 1, some are between 0 and 100 (explaining the weird plot we had on the 18 March, with observations around 0.001).
She thinks the issue likely comes from USDA, will check and clean! 
She is also wondering how to manage experimental conditions where chlling temp. is below our threshold. She had this example of a study that did chilling at -20degC (with different duration), which we do not consider as chilling (so everything is set at chillingDuration = 0, but the conditions still differed, as it was 10 days at -20degC, or 30 days at -20degC, etc...). She will create an issue about it
* Victor presented his new model and the associated retrodictive checks, and we discussed briefly about potential chilling/forcing effects
* Deirdre had already a lot of stuff on her plate! GO DEIRDRE! 

## 18 March 2026
* Christophe has worked on the provenance model, it's basically done so he will work up methods and results for it
* Mao is working with Deirdre on visualizing the egret/USDA output, we're still trying to interpret it and will await more plots
* Victor is working on his more generative model, it's cool but the data still have [problems](https://github.com/lizzieinvancouver/egret/blob/main/analyses/figures/problems.pdf)

## 4 March 2026
* Mao is working on the USDA/EGRET model, it's going and next time she'll have even more visualizations! (And she will get it running on midge.) Deirdre will help.
* Christophe has lovely provenance plots, he'll work on comparisons with a model without forcing and also work with Mao and Deirdre on understanding the model more. Whoo!
* Lizzie is searching for maps ... 


# Retreat schedule for February 2026

## 13 February 2026, 10am meeting (last day!)

* Christophe is making progress on the provenance models and trying to understand them
* Victor is making progress on the new model for seed germination but seems sad about the quality of meta-analytic data
* Mao has EGRET/USDA results -- whoo hooo! But the forcing results seem weird ... we plan to try EGRET only, USDA only and then both (and maybe do not z-score the predictors?)

## 11 February 2026, 10am meeting

* Christophe has the provenance model running (we then spent a good chunk of the morning re-debating the additive structure of nested models, Christophe posted to Discord)
* Mao is working on the USDA/EGRET data together model (some midge issues, argh)
* Victor is working on the mixture-survival model
* I was working on tracking down GBIF stuff. 

## 10 February 2026, 10am meeting 

* Morning check in followed by some work, then a 2pm departure and ... 5 hours later arrived in 'Pemberton' (which is 40 minutes north of Pemberton)

## 9 February 2026, 10 am meeting 
_Agenda_
* Review questions as a team -- any additional ones bubbling up?
* Review potential new model -- see [issue #98](https://github.com/lizzieinvancouver/egret/issues/98), especially the functional form
* Discuss USDA work -- issues 97 and 99 and next steps

_What we discussed!_

We went through the [questions we have](https://github.com/lizzieinvancouver/egret/wiki/Questions). We're still trying on the top three, of all the remaining ones there was interest around:

* Temporal assembly of germination -- how synchronous are species over time and how does that change across environments?
* How will germination change with climate change? (And what does it mean for coexistence!?)
* How do cold and warm strat change with climate change? Especially fluctuating cold and warm strat (which Mao got into during this retreat)?
* The Macroecology of Seed Germination! Including ... the diversity of cues across biomes (and dormancy classes): do harsh conditions mean you end up with the same cues and benign environments allow niche diversity via seed cues (FYI, there's a macroecology of seedbanks paper)

So we'll work harder on that soil temperature data and maybe also pull presence/absence data. 

Fun fact, according to Dan -- the Baskins say you should never run germination experiment beyond 3 weeks. That's crazy, man.

We also discussed the USDA work, see issues for updates there. 

## Monday
9:30am - check in all git issues after Eleonore check-in
10am - Full group meeting with Dan on goals for retreat -- including discuss the model
4pm - done!


## Next major team meeting: 3 December at 10:30am PDT

Be ready to describe for your team (in under 10 minutes):
* Reminder of your goal/question
* Major progress and where you're at now 
* Next steps, including any help you need

## 24 September 2025 at 10:30am PDT
* We talked for a long time about issue 91 (entering USDA data)
* We also discussed the models (issue 92) and think we should 'pick' a model later. 
* Everyone like Mao's tree!
* We're approaching check-ins being less useful and will plan to switch it up soon. 

## 10 September 2025

* Lizzie booked a place for the retreat (she should also book a BRC room)
* Mao worked on issue #32 and will update the figure
* Christophe worked on issue #48 (and white space issue)
* Deirdre will add some notes to issue #91 and we'll check tables and update the USDA data (soon)
* Next tasks are likely to be visualizing and analysis so folks should work on that!

## 27 August at 10:30am PDT

* Abundant zeros model and warm strat -- we discussed moving forward with one of the abundant zeros models, but not just running off with it, maybe considering how it compares to simpler model first. Issue updated. 
* USDA data -- Discussed what the issue is, sounds like data is locked in main text? Lizzie will follow up but said we should get more people scraping, merging and plotting for USDA. Dan is happy to help with this!
* Plotting treatments (32) Discussed, Lizzie will add notes to issues
* Provenance plotting (48), seems close! Christophe updated issue and will make a few plots, scarification is out but we may have some variation in strat stuff
* Retreat plan is 9-13 (or 14?) February!

### Folks who were away ...

Deirdre will be in the field (on a fancy island where only celebrities go) the 27th of August, but Lizzie is away 3 September so we will stick with two weeks!

Victor won't be here neither 27 Aug nor 3 Sept (shame!)

## 13 August at 10:30am PDT

- Christophe: issue #48, for now he did a figure with a very high-level of precision. We discussed the fact that we want something more summarized, and likely focused only scarification/stratification/germination variations. The idea is to identify studies with different provenances that have  #scar. > 1, #strat. > 1 etc.

- Deirdre: focus on EGRET+USDA data! Has reordered the cleaning script for USDA, because the current pipeline was not doing a good job.
Also spotted 20 tables with chilling, but for which chilling was not scrapped? Need to check with Mao why these chilling data are missing (maybe code issue)

- Victor: ran the two abundant-0s models. Since Mao's results make more sense, maybe we should stick with how warm. strat. is defined in the papers. Also, seems fine to include the warm. strat. even with a lot of 0s, only got small ESS (makes sense). Currently doing the visual checking (see issue #94)

## 30 July 2025 Update from the retreat!
These are Lizzie's notes from around noon of the last day of the retreat ...

1. We made a lot of cleaning progress! 
* We think cleanAll and everything in it is basically done. 
* We decided we have scraped enough and will not rescrape or scrape additional tables etc. unless there is a major reason to [see info here](https://github.com/lizzieinvancouver/egret/issues/88)
* We also have the USDA data pretty clean and mergeable with EGRET though some issues are showing up... see [issue 53](https://github.com/lizzieinvancouver/egret/issues/53) and maybe [issue 91](https://github.com/lizzieinvancouver/egret/issues/91)
* We closed 15 or more issues! And we opened <15 issues. So, there!

2. We talked about models to address what are the germination responses to different cues? With a big focus on warm strat (and its complexities, see [issue 89](https://github.com/lizzieinvancouver/egret/issues/89)). 
* A lot of this is on the giant post-it note flipchart but I will try to summarize
* There is a debate on whether warm strat that happens just before germination (incubation) should be added to the variables for germination temperature and germination duration (called Deirdre's definition) or somehow included separately (the idea that germination is different than warm strat is called Mao's definition).
* Or! We could just use the decision rules to select out the warm strat treatment with either the most cold strat x germ treatments or max response (if treatment num is the same). Victor is running that model now.... 

3. Other model ideas included:
* The "abundant zero model" as we called it, where we have germ temp and germ duration and cold strat (in days) as predictors PLUS warm strat in days ... and we deal with warm strat in days as being mostly 0 since few studies did it. We think this would be the best model to test for the different ideas of how to include warm strat (see 2). 
* Victor does not like this model because he thinks we should do the same for other things too, like scarification, which lead to the 'scarified abundant zero model' where we also add a binary (scarified or not) variable. 
* I started pushing for a model that Victor suggested with just days and temperature -- add up all the days, and take a weighted temperature across them. Two variables! 

4. We never decided what version of cold strat to use (or warm strat for that matter): sum of cold strat somehow like chilling is done (cold strat units) or just days in some range (which is what we are currently doing). 

5. There was a brief discussion of concept papers, but mainly on their logistics and not on topics. I personally think that any minute now they will naturally blossom alongside the data paper(s). We just need to break free from a cleaning mindset. It's coming ....


## 16 July 2025 at 10:30 am
* Lizzie is at a defence
* Christophe is in Smithers
* Deirdre worked on the retreat meal plan and updated the grocery list
* Deirdre also updated all datasetID's to have letters not numbers
* Mao is working on cleaning the USDA data. One potential issue is that we do not have a warm strat column in egret, but there is one in usda, we could either drop this when we merge it or create one in egret
* Victor has been working on his issues. There are still examples where dormancyDuration and dormancyTemp are 0 but they should have values and we need to check the paper again. Victor will make a list of studies that have this issue and let us know if he needs help.
* Dan will be ready to jump back in after the retreat
* Dan had an exciting idea for concept papers a concept paper discussing the importance of publishing failed trial data since it is still important to know how commonly germinated species will germinate under non-optimal conditions.

## 2 July 2025 at 10:30 am
* Christophe is on vacation and Mao is in the field, but Mao came! It was really fun to see her and she reported that she is working on the USDA data and it is merging but she needs to clean it more to break out warm and cold strat in other tables but she hopes to have it done for the retreat.
* Dan is in his UMD office! 
* Victor worked on making the phylogeny ultrametric, which we did not need to do. 
* Lizzie is working on double-checking issues, it's dull and she thanks Victor and Deirdre for staying after with her to discuss them. 
* We discussed retreat logistics too. 
* Also, we're using Teams for our egret papers folder now! Stop using Google Drive. 

## 18 June 2025 at 10:30am

* The USDA data has now been scraped and can be added into the larger dataset, next steps are to check that all the cleaning scripts still run---Mao will work on this
* Christophe is working on splicing in the missing species into the phylogeny, we discussed whether to add a new column of the synonyms to the main data file, but Deirdre's understanding was that is is not necessary and he could just change the tip names in the code to match what is in egret (ie the species names that we have already cleaned).
* Victor is updating the tree, he is running the code from Isidora but it is very slow and needs to be run multiple times. Since this is a commonly used tree and one we are likely to use again we agreed it is probably worth making the whole tree ultrametric one doing it once rather than multiple times over the years.

## 4 June 2025
* People have re-entered the USDA data with the new template (mostly)
* We will move meetings back to 10:30am
* If you have stuff you want to discuss at the retreat, add it [here](https://github.com/lizzieinvancouver/egret/wiki/Retreats!)

## 21 May 2025
* We had a meeting, going through issues (Lizzie did not take so many notes)

## 7 May 2025 (9:30 PDT)
* Issue 46 (cleaning names)
* Discussed: issue 43 (cleaning rules ... soaking updated now!)
* Issue 36: Has everyone entered their new USDA data? We decided to all finish by NEXT Friday (16 May)
* Lizzie wants to check in on some stuff that is not exactly cleaning: issue 28 (time courses) and getting soil temperature data (new issue)
* Lizzie is back at her spectacularly fun job of trying to get cleaning issues DONE. So see her list below ....
* Mao is working on organizing where to put methods for USDA scraping -- update _READMEscrapeUSDA.md and the methods file we have

**Lizzie's list**: a special place where (I hope) issues go to close:
* I tried to capture some of this in [What code has been double checked?](https://github.com/lizzieinvancouver/egret/issues/70#top)
* [Cleaning chill temp and duration (cleanChillTempDuration)](https://github.com/lizzieinvancouver/egret/issues/23#top) -- I think CRD is the one who should check on this now (but the double checking is officially assigned to DL) -- UPDATE: DL double checked, CRD double checked. Lizzie will check git issue and hopefully CLOSE!
* [germinationTempDuration column (cleanGerminationTempDuration)](https://github.com/lizzieinvancouver/egret/issues/18#top) -- I think maybe this is waiting on DL? But the cleaning is assigned to DL and CRD -- DL recalls we discussed this at end of retreat and we think it is fine based on what Victor's code did. Lizzie also will check. 
* Dan seems to be waiting on CRD for cleantreatments (see [issue](https://github.com/lizzieinvancouver/egret/issues/70#top)) ... CRD will review and update what's up. 
* Updates from DL/CRD/VvDM on [cleaning response variables and values](https://github.com/lizzieinvancouver/egret/issues/25#top) ... CRD will review and update what's up. 
* Other things I should add to this list?

## 23 April 2025
* Deirdre had a few questions about the USDA data scraping
- 1. We agree that Total germination (days) (which was a column in Deirdre's tables) in germination_time_days 
- 2. Confirmed that the unit of the germination_rate column is percent.
* Mao is continuing to work on the undetected USDA tables and compiling them 
* Christophe is still having issues with getting the phylogeny names, many of the World Flora functions or tutorials seem to be out of date. Seems increasingly likely we will need to find a manual option! 


## 9 April 2025
* Be sure to check in on issues: 23, 25, 70
* Schedule of meetings going forward... Lizzie will work on this, people agreed (kindly to 9:30am PST going forward for now)
* Mao will check why this lines cleanMisc.R `d <- d[-which(d$datasetID == "tang10b" & d$entered.by == "JN"),]` is deleting all data!

Lizzie scheduled the next meetings, here are some notes on who might miss when based on the Doodle (minus Dan who I did not wait for a reply from):
* 23 April (Lizzie probably miss; Victor is on a plane) 
* 7 May (everyone attends! at 9:30am PDT)
* 21 May (Victor and Mao iffy) at 9:30am PDT
* 4 June (everyone attends! Lizzie is staying with Inaki that night so will try to attend...) at 9:30am PDT
* 18 June (Lizzie may miss) back to 10:30am PDT?
* 2 July (Mao is in the field at MORA)
* 16 July (Lizzie will miss)

## 26 March 2025
* Christophe is working on matching the species to the phylogeny, now with Kew plant database for synonyms
* Victor is working on model fitting and we agreed we need to clean chemical concentration and look for evidence and theory of unimodel responses by seeds to the conditions we're studying
* We discussed a few issues in depths with particular cleaning stuff: issue #25, #23, #70
* Lizzie has stuff to do for #70 (scrape data, and eventually I am supposed to check this work -- update: Ken re-arranged the data, no scraping needed), #79 (check out paper, done) and ...  I wonder if I am forgetting something as I thought I had three.

## 12 March 2025
* _Victor and Lizzie joined on Zoom_
* Check in on ideas for analyses and make sure we clean the data for these possibilities if we think we can/should do them!
* I have a note that Christophe finish cleaning chilltempduration, check in on this (and names cleaning for phylogeny)
* Check in on stuff people said they would do

* Victor: 156 spp in model now (due to changing chilling NA issue) and removed duplicates (but should double check this) -- next up posterior checks and documentation
* Christophe: Working on synonyms
* Deirdre is done with respvar cleaning (#25)
* Mao is working on USDA re-scraping and scraping data

Misc ideas on questions/analyses ... 
Deirdre is excited about things we maybe we cannot do with data ...
* Local adaptation in seed germination (multiple provenances within a study?)
* Traits: dispersal traits, seed mass or size (or coating), presence of seed bank, masting!

Lizzie
- What treatment caused the largest response (including all treatments? Or all non-chemical treatments?) across phylogeny and/or seed classes and/or life form?
- What treatments are APPLIED across phylogeny and/or seed classes and/or life form?
- Evidence that storage is chilling? (Does model output change when you add storage to chilling or just chilling)
- Compare responses to environmental versus endogenous (hormonal/seed coating degrading etc.) cues? (From Retreat 1)
- How similar are temperature ranges in OSPREE for chilling to EGRET cold strat (and etc.) -- what is the range tested? And what is efficiency of different temperatures? 



## 26 February 2025
* Christophe will finish the phylogeny work (and finish cleaning chilltempduration? Forgot to discuss); he's working on it and figuring out if WorldFlora R package will give synonyms
* Deirdre has been busy with her paid job! Next she will hopefully close some issues, chat with Justin about chilltempduration issue (thermoperiodicity) and do some USDA work and maybe make some phylogeny plots 46 ... please check #18, #23, #25
* Victor has some cool plots: chilling seems to matter more than incubation temperature but it is early days. 
* Discussed thinking on analyses: do we need PWR? We should think of biases in the data and how to find out if they exist (see one note today in issue #46)
* Mao is working on the critical task of USDA re-scraping; she is 500 pages through and we will have to do some manual scraping but we will get more data.
* Deirdre is upbeat about USDA! Dan is ... not the same as Deirdre. 

## Retreat 10-15 February 2025!
[Planning and info on retreat here](https://github.com/lizzieinvancouver/egret/wiki/Retreats!)

## 15 February 2025: Final day ferry update ...

At the next EGRET meeting:
* Christophe will finish the phylogeny work and finish cleaning chilltempduration
* Christophe and Deirdre will finalize cleanChillTempDuration
* Mao will try to fix the USDA data 
* Deirdre will build a model for the USDA data (using min/max treatments) to compare to OSPREE (and punt discussion on merging in EGRET next)
* Lizzie will review issues and help on something if time allows
* Victor will run some models and report results.  


## 14 Feb 2025 stuff that happened in the afternoon:
* We decided we should try to get the USDA data cleaned more after finding a bunch of tables missing (see issue #36). We think we should just try to fix the scripts we have since most (but not all we think) have been automatically scraped and for some reason the R scripts do not re-label them. 
* We decided the model we will try for seedCues is: percent germ = intercept + germDuration + chilltemp + incubationTemp + germDuration*chilltemp + germDuration*incubationTemp

## 14 Feb 2025 morning update:
* How should we include photoperiod in our decision tree? Right now it is light/dark
* Include time in the model: seems like there is a circular artifact if we include forcing as GGD then time is inherently included, but maybe we just want to include time as germination duration.
* Time course data: could analyze with a more complex model, like a dose response curve. If we do not have a lot of this type of data, we could just extract the max value
* Dan z-scored forcing and averaged the percent germination in the USDA data. Very few species included and some are unexpectedly being excluded.
* USDA data: focus on the average values, massive assumption that min in one range (percent germ) lines up with min of the ranges in the treatment---will treat these are independent and increase the size of our dataset. 

## 13 February 2025 morning update:
* cleaningCoordinates is done! Added to cleaning issue and closed it.
* Lizzie needs a new task: issue on making a model that randomly assigns species with multiple dormancy classes to one and running the model and using the combined posteriors. Or we could just combine the classes and create a new "mixed dormancy class".
* cleanChillTemp duration has a few tricky paper ma18, matana16. Christophe will meet with Deirdre and Lizzie later today to discuss. 
* Baskin species name cleaning is still ongoing.
* Issue 71: everything has been double checked except cleanTreatments which is ongoing
* Fagus update: it does not seem particularly unique or interesting, all discuss chilling requirements, nothing about light
* Deirdre started looking into 'NA' values for the response name or value, things seem okay with some changes, some boring stuff to keep doing.

### USDA data discussion
* USDA data: because each genus chapter is a different author with different treatments, the phylogenetic effect would be a reflection of this more so than phylogenetic structure. 
* USDA data: because chilling is just duration we could also just use chill duration from the egret data, potentially using it in its own analysis/paper. Data is also limited because there is usually only one level of cue for each species---the model will still fit this with partially pooling across species. We will vaguely ignore this problem for the time being---but be upfront in the paper. 

### Seed dormancy class question
* Do we need to ask this question? It's not as clearly a basic science question as our others (maybe not finding out new biology). Is it just that we want to take down the paradigm? Or do we need to so we don't always to include dormancy class in our paper? 
* Analysis for Q2 (seed dormancy class and cues): a challenge is that some species have multiple dormancy classes---would need a different subset of the data than for Q1 for e.g. keeping the scarification data for the seeds with physical dormancy---does the USDA grey literature do a better job of getting info on dormancy classes.
* Dan's concern is that the dormancy classes are inferred---creating a circular logic---but we might have the best available data to test if you actually see a difference
* Could also look at within vs between dormancy class variation, this is more of a phenology question: do we see response and the magnitude of response to the environment clustering by treatment? The variation being the response to a treatment---requires multiple levels for each treatment---challenges the Baskin framework

### Duplicated data discussion
Victor was worried about controls that are duplicated. We discussed and we think it is mostly okay; sure, we may have cases where we think the authors used the same control data for multiple experiments, but that is not really possible for us to know (so we have to trust the authors here) and there may be cases where there are truly multiple controls with the same value that we delete (though I doubt this latter one). 
Deirdre was concerned about studies where the data is spread across figures/tables, but this a known problem that the duplicated data code should fix (the only other option would be asking folks to only scrape the bare minimum when pulling from the paper but this seems FAR more prone to errors that scraping everything relevant and letting the data suggest when data were duplicated across figures/tables).
* We should look into how many studies have just genus level data---we should exclude this (Deirdre said one paper had one figure with data grouped by genus, then (same experiment) broken down by species in another figure.
* Duplicated data is unavoidable in scraping data from papers that visualize data in different ways across figures

To do:
* Deirdre: double check the USDA cleaning code, look into missing values in response
* Christophe: cleanChillTempDuration   
* Mao: cleaning species names and looking at dormancy class
* Victor: looking a decision rules and storage types
* Dan: plot and model the USDA data with chill duration and USDA separately 
* Lizzie: summarize progress and take notes on dormancy classes
* Open task: revisiting the dormancy class issue---what data would you have in egret vs USDA

## 12 February 2025 morning update:
* We are still deep in cleaning land!
* To do today: Check in on cleaning (treatment, ChillTempDuration etc.) 
* Victor walked through his designRules.pdf and we discussed (see below), it's amazing, keep working on it. 
* What code has been double checked and Fagus issue
* Victor is going to guess for feces ... and then we can close it.
* Check back in tomorrow at 9am-ish! We'll try to whatsapp Dan if we meet again on storage but maybe not if late.
* Mao is still cleaning species names! She is cleaning OSPREE, Baskin and will make notes on our decisions cleaning USDA
* Christophe is working on cleanChillTempDuration
* Deirdre is busy working on weird data (fun!), double-checking USDA code
* Dan closed the crops issue after writing notes up!

More on the decision rules (see also issue #43):
* Our aim is to get the most 'natural' conditions that seeds would experience outside (so, for scarification we pick what got scarified) and to get the maximum number of chill and forcing treatments ... and this also means we pick by max germination when we don't know what else to do. 
* We talked about storage: in the fridge means 'dry storage' we decided (unless they are more specific), we may want to split dry storage into long-term and short-term (we could then pick on highest germination within) ... we need to know what % of studies have long-term storage and short-term studies... what's wet, cold, dry % etc.
* What about ones with lots of storage options where one is not clearly short or long, do we pick one with max chill/force treatments.
* Only things merging into chill are cold/wet and we should always merge that in (we could check that nothing is supercold and wet)
* To remove: NaCl, herbicide and fungicide ... more to check will go in issue
* How to deal with duplicated data: Would there be a problem with 'control' (which might always be zero)?


## 11 February 2025 updates: 
Goals for today:
* Victor is building a decision tree to help us figure out how to narrow down the combinations of treatments
* Christophe is working on updating the colors of the map he made to be the average percent germination per species per study
* Deirdre is working on checking the USDA data

## 10 February 2025 updates: 
Dan: 
* Will update methods on crop selection criteria.
* USDA status: still some duplicated columns that still need to be removed, now has a cleaning pipeline
* Discuss USDA pretreatment columns
* To-do: Mao and Dan work on the USDA pre-treatment and deciding what new columns needed and old columns to remove

Christophe:
* Clean coordinates has a numeric issue
* Map is updated---but colors need updating again
* To-do: Work with Victor to fix the clean coordinates & figure what is happening with cleanChillTempDuration & if time update map colors

Mao:
* Suggested updating OSPREE species names---which is a great idea
* To-do: update OSPREE species name based on World Flora and work with Dan on USDA and triple check the cleanRespVar code

Victor:
* Has been working on binomial and beta distribution and getting them to work wit germination rate and seed number
* But need to think about what parameters needed treatment combinations---where to include predictors
* To-do: After discussing what parameters we would be most interested in, we decided to subset the data to be as close to "control" data as possible and, based on how much data this is, decide how best to proceed.

Deirdre:
* Worked on cleanGermTemp
* To-do: finish cleanGermTemp and review the git issues, will double check the cleanUSDA code. 

Things to discuss:
* Dormancy class data: single species have multiple classes listed
* Papers with figures that only visualize a subset of parameters none with all the factors in a single figure.

End of day progress:
* The variability in treatments is making it challenging for Victor to identify key parameters, really need a clean treatment column
* What controls are we keeping in a single study? 
* Still working on cleanChillTempDuration, but still several papers that need to be looked at in more detail. 
* The USDA code is cleaned and ready to be double checked, species names are cleaned for the OSPREE data and cleaning the species names in the dormancy class dataset is underway.
* We closed a bunch of issues!!! 

## Next meeting is at 29 January @ 10:30 PDT 
In Lizzie's office unless otherwise mentioned. 

## 15 January @ 10:30 PDT 

* Deirdre is cleaning storage (almost done!) and will move the source code that extracts (and makes decisions about) `chilling' to the analyse folders
* Lots of little tiny issues still cropping up! Keep an eye out for this
* CRD is done cleaning clean coordinates 
* We decided that we will exclude cultivars of species as sort of 'crops'
* Mao cleaned USDA for species and is working on pipeline code for Justin's code ... she needs to meet with Justin to make sure
* Discuss the removal of data from momonoki79 Table 20 and 21 since it is a crop (see issue #65) -- we're getting rid of it
* We discussed how Victor should work on issue 32

## More meetings:
* 29 January @ 10:30 PDT 
* 26 February @ 10:30 PDT 
* 12 March @ 10:30 PDT 
* 26 March @ 10:30 PDT 
* April 9 @ 10:30 PDT 

## Meeting 4 December @ 11 PDT
* Dan worked on cleanResponseVar.R -- but some numbers were off, Deirdre will check after Dan sets up new issue
* Review of chilling columns overload: Dan will plot the columns or such and try to kill off some of them since we think they may be the same. 
* Deirdre is working on reviewing cleanStorage.R and is close to having numeric values! She also found some small errors in cleanChemical.R 
* Mao checked cleaning code for USDA and is checking that it will merge and will update for the new species name cleaning package. She also suggested to make it a pipeline (aka source cleaning file).
* Christophe is still 'very very close' on cleanCoordindates.R
* Lizzie flagged a bunch of issues we might be able to close after the meeting

## Wednesday 20 November @ 11 am PDT
* Deirdre has been working with Ken to update the calculation of chilling from the storage/chilling together. We briefly discussed whether we happy with our initial decision to define the cold strat threshold as -20 to 10 degree Celsius---maybe we want to change this to 0-10 degree Celsius?
* Dan ran through the USDA cleaning cleaning code and found something odd. For chilling we previously wrote code that separated ranges to min, max, mean etc---but we also have code that manually cleaned these column values creating redundant chilling columns. For now the code is left as is, but something to keep in mind and to be noted.
* Dan also checked the photoperiod cleaning code---small issue on line 33 that needs to be addressed.
* Christophe is almost done cleaning the coordinate code, particularly the comments. 
* Mao checked Britany's scarification cleaning---looks good!

Goals for next meeting:
* Mao will check the USDA cleaning code and sourced files
* Christophe will finish the cleanCoordinates code and restart cleaning the treatment columns
* Deirdre will double check Mao's chemical code and check Ken's new storage/chilling code
* Dan will check clean code for response variables

## Wednesday 6 November @ 11 am PDT 
* we continue to make great progress on cleaning tasks!
* Mao checked code for cleaning chemicals and photoperiod and is now ready for someone else to double check the code
* Christophe continued to reorganize the clean coordinates code
* Dan double checked the USDA cleaning and received cleaning code from Fredi that is now incorporated into Justin's code. _All cleaning files are in the ScrapeUSDA folder and this code creates a new data file in the input folder._
* Deirdre cleaned the main storage cleaning code but found some potential issues with the code that converts cold and wet storage into chilling and continues to work through this.

Goals for our next meeting:
* Someone should double check the USDA file cleaning: cleanAllUSDA and the two files that get sourced
* Dan will update #66 and check the photoperiod code
* Deirdre will meet with Ken and discuss his storage cleaning
* Christophe will keep working on cleaning coordinates and eventually treatments (including checking #62 since the scarification code also has treatment cleaning).

## Wednesday 23 October @ 11 am PDT
* What is up with USDA? Dan will check on this and check on any info and help from Fredi and then flag it for someone else to take on to double-check code. Dan check #66.
* Dan checked the crops! Issue closed.
* Deirdre moved some stuff around, and has started on cleaning storage.
* Mao finished cleanspecies so Lizzie needs to check again. She started cleanchemical and has some questions for Justin Ngo. 
* Christophe is paused on treatment while cleaning cleancoordinates 
* If you see an issue you think could be closed @lizzieinvancouver about this on the issue.

## Wednesday 9 October @ 11 am PDT
* Did you update your cleaning decisions? See issue #66. Christophe did; Mao did. 
* I need help on issue 18 and [cleanGerminationTempDuration](https://github.com/lizzieinvancouver/egret/issues/18) and on issue 39 (check cleanStorage.R) 
* Make sure we review: status of cleaning treatment column and entering missing data
* Getting Mark Pan involved to help check papers and code perhaps? (Update: no.)
* Any issues to close? We closed one! And flagged a couple more. 
* Fredi is stepping down from EGRET; we should check in with Dan to make sure there is not enough or tasks we need from him before he fully signs off. 

## Wednesday 25 September 2024
* Where is Fredi? 
* Deirdre is working on cleaning Selena's new data, she ended up re-scraping a lot. She thinks it is almost done, but is double-checking. 
* From Deirdre's work we talked about what to do when the complete data occurs across figures and tables (for example the experiment has results over populations in a figure and the table has the populations differently)... tables should always be scraped over figures, but what about other complexities? To be continued basically....
* Mao scraped some more data and cleaned it up nicely! Ready for more tasks. Will work on WorldFlora next!
* Dan is a little underwater.
* Deirdre ran cleanall and it's good except for clean_coordinates.R! But Christophe says it's okay ... but maybe not. She will check again, and report back on issue either way.
* Christophe finished cleancoordinates and is now tracking down all our work on warm strat. Basically Christophe has found multiple starts on this ... Fredi has some code that would be a started from USDA. Christophe will start on a cleaning treatment column ... and check out other treatment. Maybe Mao will want to help. 
* Lizzie did nothing!
* Deirdre will add new data and get it running; Mao will finish WorldFlora and help Christophe who will work on treatment; Dan will work on crops and I will work on cleantempduration and organizing myself. 

## Wednesday 11 September
_Lizzie was on vacation and Fredi was sick._
* Dan closed the USDA cleaning, #36 
* Christophe made a figure quantifying how many studies have multiple provenances
* Mao cleaned the cleanPhotoperiod issue and reviewed Selena's seed germination cleaning (which is now being tabled until the data is needed)
* Deirdre closed issue #6 and plotted recently scraped data

 _Goals for our next meeting:_
* Deirdre and Mao will fix issues with recently scraped data and the data quality issue Mao identified
* Dan will double check that no crops snuck into the data
* Dan will look at the issue with cleanGermDuration that is giving an error (see #27)
* Mao will look at the two errors in the cleanChillDuration and cleanStorage that are giving errors (see #27)
* Christophe will work with Mao on merging the cleanCoordinates code into the cleanAll.R and follow up with Lizzie about the plotting point (none of us remember what exactly we wanted to visualize here).

## Wednesday 28 August 
* Justin asked in issue 30 about to show natural scarification in his images. And we should suggest species for the two examples.
* Deirdre will hopefully close #6 (data entry loose ends soon)
* Dan closed #53 (yay!) and Lizzie will look at #36 (Update: she did, we need to do some final cleaning tasks for USDA and I made a new issue for phen and seed data) and then Dan will work on getting germTempDuration
* Dan will take on issue #12 -- crops! 
* Fredi will soon work on plotting data USDA
* Issues #39, #44 and #23 all relate to chill and storage -- which Ken is leading up. Deirdre will check on status of these issues. 

## Thursday, 22 August 2024 (12pm PDT)

* Dan closed an issue, is working on USDA cleaning. We discussed that Dan is not in charge of phenseed, but should finalize with Justin (probably #53 and 36) actual germination data. And don't forget! Taking backup on issue 18 and ready for more soon, when done with USDA issues.
* Fredi is finishing some USDA issues related to cleaning (will finalize the code for Dan to source), then could work on 54 (plot USDA); and will have Lizzie look at some levels for USDA code. And then will tackle 41 (scarification).
* Deirdre will put methods README in a docs/methods folder (pointing to all methods-related info). Also, we [made some notes on what to do with missing data here](https://github.com/lizzieinvancouver/egret/wiki/Data-Scraping). And she will check 6 for closing. 
* Lizzie is working on helping close some issues, and getting major cleaning organized. She will also set up next meetings.


## 15 August 2024
It was a short meeting as many people are away. Updates are as follows:
* Fredi worked on [issue 53](https://github.com/lizzieinvancouver/egret/issues/53)---updating code to clean USDA data and format it to be merged with the egret dataset.
* Deirdre continued to work on cleaning the data and input folders ([issue 59](https://github.com/lizzieinvancouver/egret/issues/59))
* Deirdre looked into [issue 26](https://github.com/lizzieinvancouver/egret/issues/26) regarding response variable units and noted what units are reported for germination rate data
* Deirdre started a document with details on how data was scraped and what decisions were made, this can be found [here](https://github.com/lizzieinvancouver/egret/blob/main/notes/egretDataScraping.pdf). As part of this, I summarized the decisions made in [issue 14](https://github.com/lizzieinvancouver/egret/issues/14) and closed it while redirecting everyone to other related issues to use moving forward.

Decisions: 
* Fredi will look into adding his code to the repo and having it sourced in existing cleaning code that Dan pushed
* Deirdre will continue to add to the notes on notes/egretDataScraping (which should also be renamed perhaps) 
* Fredi and Dan will work on adding to the notes/egretDataScraping details on how the USDA data was cleaned
* Deirdre will follow up with Selena and Justin about the data they are re-scraping, and Ken on the progress on cleaning chilling 

Lizzie's pre-meeting reminders:
* We need to clearly write down the plan for fixing major issues in papers somewhere (and link to it here) as I am still failing to tell people what to do and it's holding up some issues. Deirdre, can you make sure this gets spelled out and communicated? I know Justin and Ken have some things they need help on related to this. 
* Stuff I (Lizzie) did: tried to chime in on issues and I added notes/otherSourcesSearchDec2023.md and closed two issues, but not too much more just now. I will jump back into my tasks when back. 

## 2 August 2024
REMINDERS and topics from Lizzie:
* How about an underscore before README? So _README.md for example. Decision -- let's do it!
* Please follow camel case.
* Please embrace friendly lab reminders!
* Please try to find the most relevant issue for things ... 

Decisions
* Lizzie can close 15 and probably 20 (also USDA)
* Dan is working on 53 and 36 (also USDA) and taking backup on issue 18 
* Dan is closing out issue 60
* Deirdre: check in on issues 44 (chilling data entry) ...  17 (holding zone after meeting with Lizzie later), 62 (holding for Britany)
* Frederik is working on 52 (plot USDA) and we flagged 39 for needing help. 


## 25 July 2024
[Link to issues here](https://github.com/lizzieinvancouver/egret/issues)
* Dan is prioritizing issues 15 and 60
* Frederik is working on 52 (plot USDA) and could work on 45 and 54
* Christophe is cleaning coordinates
* Mao is working on 42 (photoperiod) and helping with 18 (which relates)
* Lizzie is organizing major cleaning with Deirdre and working on studydesign code (issue 32)
* Deirdre is organizing major cleaning with Lizzie and working on phylogeny

# EGRET in the air, swooping around! Retreat 2

## Retreat Day 5 (12 July 2024)

Saturna lighthouse Pub notes: 12 July 2024

**We'll start meetings every other week, next meeting may be: Thursday, July 25th at noon PDT**
- Mao is almost down with making a light/dark column and will update the issue
- Mao also will check chemical cleaning file for far-red and also GA4 and GA5
- Team provenance is Mao and Christophe; they will work on it and get back to us
- Christophe will also finishing cleaning a few scarification by editing cleaning/source/cleanScarification.R 
- Christophe will finish clean coordinates issue and pass to Lizzie or Deirdre to check
- Deirdre is overseeing data re-entry
- Deirdre is also doing the phylogeny overview (see issue for what to plot)
- Deirdre is also working on MGT
- Deirdre will also take a Quick Look at cleangerminationyear and report back to Lizzie on what to do. 
- Lizzie is doing the following: general cleaning in cleaning folder, checking Fredi's code for USDA cleaning, checking others code when asked, work on study design -- including interactions
- Fredi is working on the Fagus issue some 
- Fredi is also finalizing the vocab/figure issue with Justin
- Fredi is also working on merging in USDA to EGRET and getting it set up and ready to run (ask Lizzie to look at it)
- Fredi will also make plots of USDA data
- And Fredi will count unique types of feces

## Retreat Day 4 (11 July 2024):
We have been talking about how to subset down to things that vary. I put the notes in [an issue](https://github.com/lizzieinvancouver/egret/issues/43).

## Retreat Day 3 (10 July 2024):

**Tasks (ones Lizzie got off giant post-it)**
1. Not sure (not on the page Lizzie wrote managed to write down before we left Saturna)
2. Not sure (not on the page Lizzie wrote managed to write down before we left Saturna)
3. Not sure (not on the page Lizzie wrote managed to write down before we left Saturna)
4. Get MGT and look at plots of percent germination data (DL) -- falls under [existing issue 28](https://github.com/lizzieinvancouver/egret/issues/28) and see also issue 25
5. Update species numbers across databases for dorm classes (Mao, see [issue 31](https://github.com/lizzieinvancouver/egret/issues/31))
6. Worry over response variable (long-term [issue 33](https://github.com/lizzieinvancouver/egret/issues/33))
	- % germination OR convert % to seeds germinated and include total seeds in model
	- MGT
	- We expect similar responses for MGT and % germination
7. Supra-optimal germination temperatures? Dan is working on this, [see issue 40](https://github.com/lizzieinvancouver/egret/issues/40)
8. Look at scarification/storage/warm strat variation and how much data on each we have.
9. Look at how different treatments were applied to species of different dormancy classes, including number of treatments and treatment presence (is there a treatment or an NA?) -- Mao with study design help.
10. Check Fagus data in EGRET and USDA, and also read up on Fagus in Baskin sq and in USDA (use this as chance to confirm that USDA data was scraped well), see [issue 45](https://github.com/lizzieinvancouver/egret/issues/45)
11. Move OSPREE model to EGRET (done, we move the phylogeny model)
12. Fix column names (Lizzie, done)
13. Finalize for now the cleaning folder and cleaning scripts (Lizzie) --[issue 4](https://github.com/lizzieinvancouver/egret/issues/49)


**We also reviewed our three questions**

Q1: Dream would be a mu plot with effect size on x axis and things like chill, germ temp, storage, warm strat on y axis. Thought was species would not be normally distributed usually though as for scarification and warm strat it might vary for species in certain dormancy classes. We feel pretty confident that we can include chilling (duration and/or C, or chill portions) and germination temperature, but we need to look into (there should be issues on all of these now):
* light/dark
* scarification
* warm start
* storage (long discussion: is this a cue or not? Dan argued for not, especially when it is LONG, but Lizzie argued that it seems like it could be, especially when less than a year, and could just not be interpreted that way)
* **We should add phylogeny to this question!**

Q2: We did not discuss as it seemed like it would come out of other work.

Q3: We said we'd fit two separate models to start (for seed germination data and for leafout data) and then extract posteriors and try to compare (1) fit models for seeds and for budburst, 2) extract posteriors, plot 3) ponder next steps, we wrote). 

We assume we can compare:
* forcing to germ temperature
* chilling and cold strat (but we also discussed looking at autumn temperature in the range and whether it correlates with effects of storage, if so we may want to consider: (cold strat + wet storage) ~ budburst chilling
* photoperiod (budburst) and light/dark (seeds) MAYBE


## Retreat Day 1 (8 July 2024):

**Reviewing questions ...**
* How much variability is there within species and within dormancy category?
* Forecasting germination?
* For question, `How similar are cues for seeds versus for leafout (juvenile vs adult)?' could we pull the chill/cold amount for highest germination and highest leafout (percent or earliest?) and correlate.
* We discussed light needs for seeds (may need to clean photoperiod column if we want photoperiod) or we may want to know light or dark
* Percent germination curves versus extracted highest germination (% germination on last day of time course) and we need to know what germination response we want ... 

**Treatments we care about:**
* Forcing, which is incubation or germination temperature
* Cold treatments

**Tasks we decided we need to do** -- I just made issues for all of them.

**Tasks we may want to do:**
* Sequential treatments ... can we flag them?
* Subset to PD for some analyses (or unknown)? (Or show that these classes are not so critical). 
* Scrape for term Baskin mentions in paper, especially in Methods? 




# EGRET takes off! Retreat 1

It would be great at the end of the week to have the following:
* [Do the small things we should do](https://github.com/lizzieinvancouver/egret/issues/7)
* Have a first pass at answering: How similar are cues between juveniles and adults? 
* Have some ideas of how bad the models will be and think on what to do about it ...
* Read up on germination models (see new drive folder) and discuss -- WEDNESDAY!
* Clean data started and in happy progress
* List of other data we may want (climate etc.)
* Look at studyID x species overlap (can we separate these effects?)

## Retreat Day 4

We started [a list of our major questions](https://github.com/lizzieinvancouver/egret/wiki/Questions). For one of these we need more data on our OSPREE species. So we're working on reaching out to seed folks and looking up Baskin ref papers for our species (along with searching for new papers using exact species names).

## Retreat Day 2.5
_I say 2.5 as it's actually day 3 as I type, but yesterday was a travel day_

Things we covered at noon meeting
* Modeling questions (also literature questions)
* Compare visualizations and findings from 8 studies work
* Check the data entry for your TWO studies 
* Next steps
* Don't forget: WhereDataCodeLive ... which is partly gone. Lizzie will see if Harvard can track down anything. 

Discussion points ... 
* What is storage vs warm strat vs after-ripening (storage is how long they stored it for forestry studies etc., not really treatment) -- after-ripening is basically storage
* germ duration -- can we use this to get to convert days to degree days? 
* go back to papers and see if they report a type of dormancy? (Random thought by Lizzie)

How can we slim down the data or make a good plan?
* picking out control for each study seems necessary
* We could do searches on OSPREE spp. if we really want to answer our query (we only have 20 overlapping spp now). 
* use Baskin data to toss out a bunch of studies (PD vs MPD) 
* use respvar to toss out lots of data (see issue #10)
* Or use data to test the dormancy class idea -- paper on continuous responses vs categorical? (ND seeds should not respond to cold treatments, whereas MPD species should be responsive) 
* convert to chill hours or such and convert days to degree days? Thinking of a cold stratification as a continuous variable is novel. 


To do next ... 
* germ response as a task to standardize -- see issue #10 ... look at respvar -- how often do have time courses? Lizzie starts, then Deirdre, then Dan tomorrow morning
* how many studies do we have the curves for? (Time courses) Deirdre is on it ... 
* dormancy classes from Willis (Charlie Willis runs the Baskin database now): Frederik on it. 
* other datasets on germination? [New wiki on this!](https://github.com/lizzieinvancouver/egret/wiki/Seed-propagation-resources)
* UFS handbook for germinating woody spp. and Idaho Native Plants info ... and we need European equivalent (Rudolfph & Leak FS handbook)
* how many papers by the Baskins? NONE! We think this is because they never say anything related to time in the abstracts perhaps ... 

## EGRET takes off! Retreat Day 1: Afternoon ... updates on tasks and cleaning issues discussion

* We have 341 spp currently; the phylogeny we pulled is missing genetic info on 61 spp. and missing 3 genera! Missing `Alstroemeria, Erblichia, Porteresia`
* Only 26 species occur across more than one paper... And one of those is Northern wild rice. So, give up on species vs. study ID it feels like (arghhh). 
* Lizzie looked at the folder and wants to fix it.

## EGRET takes off! Retreat Day 1: Updates on ideas/hypotheses (group meeting)

* Where to bump up against the real seed people is dormancy classes: something that doesn't respond to chilling is classified as 'non-dormant' or 'physiological dormancy' ... if this is true, it should show up in the data. We can read about the history of the dormancy classes in the Baskin & Baskin book. 
* Non-dormant is a term applied at the species level (or maybe eco-types sometimes). There is a term for endo- and eco-dormancy (maybe quiescent?). 
* Do they have the same issue as chilling and forcing as a model: Seed germination have a better sense of the underlying physiology of seed dormancy (compared to leaf phenology people) that is happening with GA/ABA stuff.
* We should be thinking through alternative modeling approaches that fit with germination models. Baskin canon says all germination studies should report 3 things: max germination, germination rate, some metric of spread. 
* How to use DRC? You cannot have dormant and non-dormant species together, it breaks a regular DRC. Sort of like a hurdle model (look up my hurdle model code). 
* We should calculate chill hours for adult/juvenile question. And Frederik wants one that includes freezing temperatures. 
* Concept paper: Thinking about soil temperature variation being lower has maybe led to lower thoughts on thinking about variation in stratification temperatures ... and predictions on forecasting of climate change impacts on soil temperature (Dan seems to think a lot on this). Prediction is that chilling temperature variation in OSPREE is much higher than stratification temperature variation in EGRET -- because OSPREE is trying harder to look at this variation. 
* How is warm strat different than germination temperature? We don't know. 
* Seeds can re-enter dormancy through high temperatures ... 
* Photoperiod etc. is less relevant to seed germination people than light/no light.
* Simulate data and then try to fit different models .... 
* Does the seed environment select for the same type of cues as the bud? (Juvenile/adult question) Dan predicts OSPREE species will have some cold stratification requirements (but dispersal time of seeds will also matter). 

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
10. Relating to 5 (concept paper): How similar are temperature ranges in OSPREE for chilling to EGRET cold strat (and etc.) -- what is the range tested? And what is efficiency of different temperatures?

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

## Useful resources:
*[Baskin Dormancy Database](https://docs.google.com/spreadsheets/d/e/2PACX-1vQT6PoytQP3NP5RyoMb3zSXxoMmNj6rdkkyTv5CjE-jdqeovJJcEVr8OGND_L9P0nvYgdcepDACL8HX/pubhtml)