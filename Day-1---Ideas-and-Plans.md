### How the Team Came Together

This repository is for the Final Project of a team of students from the Makers October 2019 Cohort. We are Liat, Topher, Shubs, Muna and Matt.

We were offered a range of options, from DeepTech projects, to games, to fitness or travel apps, and to hardware-based ideas. Three of the five members of the team picked the hardware option on the day. The other two (Topher and Muna) were away from Makers that day for personal reasons, and were assigned to the project. 

Liat, Shubs and Matt sat together on Monday afternoon to go through their ideas of what we wanted to make. Liat had the hardware with her, and we came up with a few ideas. We imagined a user, potentially with accessibility issues, that would appreciate some way of knowing who was at their front door and a way of knowing they were there. By using two Raspberry Pi's, we realised we could use a motion sensor and camera to recognise a visitor, send a picture of whatever triggered it, and also use an LED scroll Phat to provide a notification. 

The initial idea is to use the Twitter API Twython as an in-between system - when the motion sensor activates it'll write a Tweet to the dedicated account using a specific hashtag. The second Pi will be searching for that hashtag, and when it finds it the LED scroll Phat will activate and display. 

The tech we're using is Python for the code within the Raspberry Pi's, and the Twitter API Twython. 

### Future plans

As a group, we've also spoken about a few additional features or plans that we'd like to put in place if we can:

- using an IFTTT ("If That, Then This") app instead of using Twitter. This allows us to avoid privacy issues over putting pictures of visitors up on a public website. If this isn't achieved, we'll be very careful about images taken at the Demo Day and have a clear sign. 
- adding a dashboard feature that allows you to view old pictures directly, and see the list of Tweets posted, and so forth
- adding an audible notification to the LED scroll Phat, such as a buzzer
- making the visual / audible notification a wearable device