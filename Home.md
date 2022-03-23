### Welcome to the AI4RID wiki!

AI4RID is a group effort to coordinate AI activities at CLAS12 for physics reaction identification.


#### Agenda for Meeting (March 24/2022)

As a long term plan we need to create a knowledge base for everyone in CLAS12 collaboration, 
this will help people to get started with their project.

- Establish which variables are suitable for reaction ID (they will not all be, just using 4-vectors for example might lead to biasing results depending on how they are trained)
- What are the best classifiers and how to configure them. (depends on the framework used)
- Should we develop common software interfaces/data structures? 
- How can we validate these procedures for CLAS12 analysis notes:
   - and this point is tied tightly to the previous bullet, in order to validate the method one must have common software and/or common data structures for other people to be able to validate the results without much effort.


#### Minutes of First meeting (March 10/2022)


Participants: Derek Glazier, Richard Tyson, Gagik Gavalian, Bryan McKinnon, Will Brooks, Nick Zachariou, Noemie Pilleux, ....

Several Presentations by participants:

- Derek - Reaction Identification with [Boosted Decision Trees](https://github.com/JeffersonLab/AI4RID/blob/main/presentations/10_03_22_Intro_Glazier.pdf)
- Richard - [J/psi with ML](https://github.com/JeffersonLab/AI4RID/blob/main/presentations/10_03_22-Richard-Tyson.pdf)
- Adam - [CND Proton Contamination removal](https://github.com/JeffersonLab/AI4RID/blob/main/presentations/10_03_22-Adam-ml-analyses.pdf)

Discussion:

There was a general discussion on how to merge efforts on AI developments for CLAS12.
- should there be standard software package everyone uses ?
- how do we integrate machine learning into workflow ?
- May be standard data structures should be used ? 

Discussion on how to involve more people in trying AI/ML. It may be useful to start with:

* preparing curated data sets for the on going projects and have a code available for people to try.
* have Jupiter notebook examples, for people to just jump into it.
* we may have tutorial sessions, with larger audience to show available tools 
   * ROOT examples perhaps (Derek agreed tentatively)
   * Python examples (no one agreed yet, looking for volunteers)
   * Java example (Gagik agreed)
