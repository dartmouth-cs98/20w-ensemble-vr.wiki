* Sprint #1 Retrospective: 
    * members in attendance:
        ![selfie proof of meeting]()
        - [x] James Lee
        - [x] Ryan Hyun
        - [x] Marshall Peng
        - [x] Bryan Shin
        - [x] Myles Holt
        - [x] Soohwan Park
    * what worked well
        * We delegated tasks well and were able to work independently successfully.
        * We were able to integrate oculus into the unity project and have it work for all members.
        * There were few merge conflicts and those that did come up were not significant.
        * Our general workflow was managed well and we were able to adapt to newly found difficulties in our issues.
    * what didn't
        * We had trouble structuring the project in GitHub. Going forward we need to work on keeping only necessary files in Github, and finding a way to efficiently merge changes made between members.
        * We had some trouble working with Maya.
        * Oculus hands, which is an important feature in our application, is buggy.
        * The score following team had difficulty with understanding the Markov model papers and couldn't deliver an implementation this week. 
    * self assessment on progress
        * where are you in relation to progress towards product and milestones? 
          * We are on track in terms of the Unity and Modeling side of the application. We have basic models for most the things in the concert hall, which we plan to improve upon throughout the coming weeks. We are about 15% done to creating a basic demo for the front end.
          * For the score following algorithm, we have found many different approaches and are considering pivoting to a different one to have a higher chance of meeting our MVP goals. The Markovian models that we started with are becoming harder to implement as we delve deeper into the literature. A reinforcement learning approach seems more feasible at this point given that we can access a library with robust components using intuition described in a well-updated paper.
          * give an estimate of how far towards your goals you are, do you think you're on track? 
        * lay out *each* of the following weeks till end of term with brief goals for each
          * current week:
              * create front and back stage models.
              * create instrument models.
              * decide on a model to train musical data on
          * week 7:
              * create audience and audience hall models
              * create user flow within unity (buttons, selecting instruments, etc.)
              * tweak any components of the model unsuited to musical accompaniment and conduct testing using MIDI instruments
              * understand how to dissect MIDI files and read messages as testing data for the model
              * work with detecting monophonic real-time pitch
          * week 8: goals, etc
              * create audience member movements and animations
              * Optimize the model and wrap it in a companion script to run in tandem with the Unity project
              * understand and implement polyphonic pitch detection
          * week 9:
              * create orchestra members
              * improve all created models for demo
              * Separate audio channels for the ensemble members' accompaniment to come from different sources
    * briefly summarize any other topics/discussions
        * We discussed whether or not we should move Unity assets to Unity for Github as some assets exceed Github's limit for file uploads (100MB). 