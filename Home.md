## INTRODUCTION

This blog is for team D-Railed (named in a moment of inspiration by Ollie) and will give you an idea of our approach when tackling the Makers Academy challenge... Acebook.

The challenge itself stems from the eighth week of the Makers Academy software engineering bootcamp and introduces all us students to Ruby on Rails, and testing the water with the Agile development methodology.

### Monday 17th June 2019

Day 1!!

First things first we set up a Trello account, luckily for us the coaches had set it up with a complete list of user stories and a small nudge in the right direction to get us started. Having not used Trello before we approached it with a bit of trepidation but soon realised that it is brilliant!! Allowing us to set goals, keep track and delegate tasks with total ease.

With most of the day spent in the project brief and immersing ourselves in the project requirements we decided to try our hand at setting up the environment; this would need a link to host the project on Heroku, and setting up Continuous Integration and Deployment via Travis. Only having a couple of hours left in the day we thought we'd have it nailed before evening yoga... little did we know.

We decided to split ourselves into two teams of three, we wouldn't necessarily do this again, however, as we were all new to rails we thought it would speed up our approach having more heads focussing on a single problem. Ollie, Vlad and Cosmin would look at hosting our project on Heroku while Magnus, Edina and Lucy would work on achieving Continuous Integration and Deployment ([CICD](https://medium.com/@nirespire/what-is-cicd-concepts-in-continuous-integration-and-deployment-4fe3f6625007)) through Travis. GET TO WORK!!

Needless to say when yoga time came about all we had done was research the setup procedure and have a (marginally) better understanding of Rails. We hoped this would ourselves up for a strong Tuesday!

### Tuesday 18th June 2019

Starting out again on Tuesday we were all feeling slightly more confident on rails. Many of the group had managed to complete the walkthrough of rails from their official [getting started guide](https://guides.rubyonrails.org/getting_started.html).

We had our 10am morning standup where we looked again at the specifications and came up with a feature model (see below); this took a fair amount of time but hope it stuck to the old analogy 'time spent in recce is seldom wasted' and would pay dividends when it came to writing the code. To complete our standup we came up with a plan for the day which was to (hopefully) setup the environment by mid morning and start coding in the afternoon.

Starting out on the setup our error was to have two separate groups doing something that is inherently very similar; the work in travis was directly incorporated in heroku and visa versa. With both teams being new to this we struggled on for most of the morning, trying all the while to work on the CICD across two computers and encountering plenty of problems with our sync. Fortunately, our lunchtime standup would highlight this issue and make us re organise our setup, for the afternoon three of the team would continue their research on rails while the setup continued on a single computer. TESTS GREEN AND AUTO DEPLOYMENT ON HEROKU!! SUCCESS!! 

Now to start our carefully coordinated plan to start on the code and nail the sign up page by the end of the day. Again, as Rails was new territory, we adopted mobbing as our development process where all of us crowded around a single computer to complete the first feature. This worked well as it allowed us to learn the code and made everyone learn at the same pace, however, be wary of having too many on one computer... six is about the limit.

By the end of day 2 we were 90% of the way there with the sign up feature, and after a night of rest and rails research we were confident of an 'ell ova good Wednesday. Full steam ahead!!

FEATURE MODEL:
![feature moedl](./images/acebook_feature_diagram.png)

### Wednesday 19th June 2019

Coming in on Wednesday feeling a little more confident on rails made a big difference. We made use of two awesome resources to start out with; the [rails starter guide](https://guides.rubyonrails.org/getting_started.html), and [ruby on rails in 60 minutes Youtube video](https://www.youtube.com/watch?v=pPy0GQJLZUM&t=2643s). Both tutorials demo setting up a CRUD (Create Read Update Destroy) application which is exactly what the Acebook user stories were asking us to do... 'This'll be a walk in the pack' we chimed in unison.

Our morning standup was focused on what we needed to do for the day. Alice (our coach for the week) sat in on it and had suggested having a 'where are you at with the project?' from each person in the group ahead of jumping into the planning. As our second standup there was definitely room to improve its structure, but even as novices to Agile each individual came away with a picture of what they should be looking to achieve over the course of the day, an alright start for a bunch of group development newbies.

The plan was to split into two teams of three and work through the two features that were clearly separate, the sign-in/signup feature and the create, update and destroy posts feature. We felt that there shouldn't be too much conflict in the code, while the development teams of three would allow us greater flexibility as we continued to find our feet with ruby on rails.

Starting out our progress was good. By mid morning the posts team had made some in roads into their user stories while the signup team had completed their feature... seemed like a great time for a merge. This is the point at which we came across our first blocker. The merge was a complicated one for anyone who is new to rails, and being unfamiliar with the code it is all too easy to become lost in it; this is what we think happened on this occasion. The next 2-3 hours were spent untangling. This was our first major stall and good lesson learnt! Small, frequent and uncomplicated merges are crucial when coding big features - may not be by the book but definitely something that would have helped us on this occasion.

By the afternoon we were clear and able to make headway into the the sign-in and posts features. While the pace of work wasn't what we had planned for, we were certainly ending the day with an even clearer picture of the power of ruby on rails.

### Thursday 20th June 2019

Already Thursday! AT LAST we felt we had a grasp on the basics of rails, so today was the day where progress into the features would be made.

We started with a bit more structure to our morning standup. We had an initial round robin with a 30 second 'where you at with the project' and 'what you'd achieved', a seriously good process to set the scene ahead of planning (, plus you get to whinge about the trials and tribulations of navigating around the rails Labyrinth and a hellish merge yesterday, but who doesn't enjoy a good whinge?). Secondly we planned off our feature model which made delegation of tasks way easier.

The plan was to start pairing for real as opposed to working in groups of three or mobbing. We still had the two larger features to finish off, the signup feature which was taken by Vlad and Ollie, and the posts features taken by Magnus and Cosmin. Meanwhile Lucy and Edina would tackle the additional feature of adding a 'like' option to each post. As a lesson learnt from the previous day we would be trying to complete smaller and more frequent merges. Time to get to it.

The pairing gave us a flying start. Everyone was fully invested in their own features but also had a good understanding of what was happening elsewhere in the project. Each group came across their own blockers but we now knew we had a fully functioning master that we could always fall back on. By the end of the day we had a posts feature where you could update and delete a post (it still wasn't user specific but nearly there), a sign in and sign up feature, as well as our very 'likes' feature. Some smooth progress. Tomorrow would be the day for the various branch merges, and given the drama the previous one landed us in there was a bit of nervous anticipation.

### Friday 21st June 2019

With some wizard like work from Edina, Vlad, Lucy and Ollie our merge worked like something close to clockwork, or at least the next best thing. With the signin/signup and likes features now in the master we were cooking on gas.

Ahead of bringing the updated post features into the master we had our end of week retro with Alice to check over our Agile process and make sure our project was up to speed. Our big tick was that we have a working app, deployed on Heroku via Travis! Hell yeah! But also plenty of things she would like to see... 1. a name field that then displays the relevant user next to their post. 2. Some styling would be good. 3. The ability to unlike a post.

Another big take away from our session with Alice was that all of us didn't necessarily have a thorough understanding of the request/response cycle or MVC model of a ruby on rails web app. To try and remedy this we took another 30 mins to try and draw it out ourselves, the big '?' that came out of those 30mins was how the hell does 'config/routes.rb' look after our controllers!? Deciding this was a little above our pay grade (and to stop any more confusion) we decided to ask Alice to give us a hand. After a session on the white board we had an invaluable overview of how data works its way around a ruby on rail application! Ollie also came across another seriously useful [Request Response Cycle article](https://www.codecademy.com/articles/request-response-cycle-forms) from Codecademy.

Another aspect we had picked up on, and which Alice was able to help us out, was that we had only be implementing feature tests to test drive our application, and had, up until now, not been working with unit tests as we simply didn't know how to implement when using rails (the entire model is managed by active record and rails... where do we start!) Alice handed us a helpful resource, [what should we test in a rails app](https://github.com/makersacademy/course/blob/master/engineering_projects/toolbox.md#what-should-we-test-in-a-rails-app) (being late in the day the testing itself would have to wait until next week).

Coming back into it we got the posts features merged and launched into as much 'cleaning' of code as possible before letting loose over the weekend.

### Monday 24th June 2019

Coming back in on Monday we had two new MVPs (Most Valuable Players). Edina had gotten into our 320 + rubocop fixes and knocked it out the park, the number of single apostrophes she replaced with double apostrophes makes the mind boggle! Damn it looked clean. Vlad had also spent time on a couple of the features, 'users can only update their own posts' and 'cannot edit a post 10 minutes after it was created'. It's one hell of a lift coming into work on a Monday to be told you're even further ahead than you initially thought. Edina and Vlad have made a friend for life!

After our morning standup we split into our pairs and focused on merging the work completed over the weekend, styling, and a handful of the smaller features, such as the password confirmation and adding an edit feature to the post object. Unfortunately what seemed to be a simple merge inevitably turned into more of a marathon. We encountered a number of issues over merging two branches simultaneously... this was our moment of group acceptance that merges are rarely easy!

While the merge was ongoing our cohort Slack channel livened up and Katerina hit us with a number of new user stories, with a nudge to drop what we were doing and immediately move onto these new features. Luckily for us the merge was close to being finalised and with only a handful of the original user stories remaining, moving onto Katerina's didn't create any issues. On completing the merge there was just enough time to read through and discuss the new user stories, update our trello, and shut everything down before looking at delegating the features on Tuesday morning.

Finishing the day with an up-to-date master deployed onto Heroku was a positive, even if our Monday achieved more in problem fixing than actually developing our app. At least we would be hitting Tuesday with a working app.

### Tuesday 25th June 2019

As they say, new day, new MVC model. We had been conscious that our app was growing in complexity which was increasingly hard to follow, in order to manage this we put together a fresh MVC model by following our tutorial with Alice the week before. Additional the likes feature had required a new table so a CRC model seemed appropriate.

Over our morning standup we realised that the new features Katerina had given us were significant. As opposed to the majority of features which can be added in small commits, these would have ramifications throughout the code and would, no doubt, come with teething problems.

MVC MODEL:
![MVC model](./images/acebook_request_response_cycle.png]

CRC MODEL:
![CRC model](./images/acebook_crc.png)

### Wednesday 26th June 2019

Coming in on Wednesday morning we knew there were lingering problems associated with our new 'view posts on your own wall' feature (regardless of how awesome it is). For starters the update method within posts was throwing issues and we still hadn't merged the tonne of work that had been completed the previous day, meaning our master branch was a long way behind. All of this came out in the morning standup which emphasised the importance of brining everything up to speed before moving onto new features.

First up Edina managed to singlehandedly tackle our update posts issue. We had known there was a problem with the rails path, however, having tried multiple variations from the rails route we couldn't get to the bottom of it and low and behold it was a seemingly straightforward fix of 'posts_users_path'. Another blocker taken down. The next task was to bring our branch up to speed before looking towards implementing new features.

We hadn't stuck to our mantra that we took from our first week to only merge small amount of code at a time, although is was now clear this would not always be possible, what we had implemented was a big change to the app which had affected the entire code base. Remarkably, our code was testing green on Travis but with six heads around a single computer we hit a number of blockers associated with our database migrations on Heroku. With the issue highlighted all we need to do was understand the tech ahead of cracking the problem, and a simple change to a column name on TablePlus fixed it. Now... a current master deployed successfully on Heroku. 💯 💯 🥇 

Mid morning we came back together and looked at what needed to be completed. There were a number of smaller features that needed our focus, Vlad had been spending time getting to grips with bootstrap (for styling) and was now in a position to get it into production, and finally we still needed our search function. As ever there were smaller fixes around logging in when no user details were held in the terminal etc etc.

During what was left of the day Vlad pulled out the big guns on the styling and went for a meerkat theme, thinking it would bring a 'inclusive' feel to our social networking app. There were also calls to have a floating image of Cosmin (see below) to appear on the screen every so often... sadly this was vetoed.

![Cosmin](.images/cosmin_selfie.jpeg)

### Thursday 27th June 2019

Fixed error with displaying wall owners name on posts/index.


### Summary of the day
Mobbing on beginning the sign up page


### What went well
Got travis and heroku up and running
First pull request and merge to master

### What we could do better
Mobbing session could have been done in one of the bigger rooms with a projector. 

## Wednesday 19th June 2019
### Summary of the day
Split into 2 teams - 
Ollie, Magnus and Lucy working on viewing, updating and deleting posts
Vlad, Cosmin and Edina working on Sign up, Sign in and Sign out

### What went well
Merge to master and deployed to Heroku

### What we could do better
Better structure to our stand ups and planning meetings (feedback from Alice)