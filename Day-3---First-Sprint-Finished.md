The first sprint is over and we've got through a lot in only two days. Not least of which we've had to make a few changes on our project; both in terms of what we think we can achieve and the kind of project we're going to end up with next week. 

Topher joined the group fully on Tuesday morning, and we got him up to speed with our intentions. 

There were a lot of hardware challenges over the first two days in terms of connecting the motion detector, the camera, and with getting the Raspberry Pi's connected to wifi for their needed updates. We spent most of Tuesday wrestling with these issues, rather than writing code. However, this was all a useful learning process for the team, as apart from Liat none of us had used a Pi before. By the end of the sprint we have a working system as follows:
- activate the motion sensor
- camera activates and takes a single shot picture
- image is saved on the Raspberry Pi
- a notification is sent via www.ifttt.com (If This, Then That) to a phone, giving date and time of when the image was taken

Using IFTTT was a big step forward towards our final goal. It's a brilliantly simple system that allows you to specify a trigger for an action. In our case, the trigger is when the motion sensor is activated. That then causes the notification to be sent to a specific phone number. There's lot of scope for us to adjust, change and improve on this system over the next week. 

We also had to write the Python code to get all this working, and host it directly on the Raspberry Pi. We're attempting to write tests for the code, although mocking the motion sensor input is taking a lot of research. It's on the list for the next sprint!

Wednesday afternoon got us to a place where we were questioning what to do next. We realised we only had a few lines of code, and no matter how many more 'bells and whistles' we added to the hardware it wasn't going to make this a full-grown Final Project. We spoke to Alice, one of the Makers Coaches, about where we could take our work.

Having spoken to her, we've decided on our next steps. We're going to create a website through Ruby On Rails and host it on Heroku. This website will receive the images taken, store them, and return a URL back to the Pi. This URL can then be included as part of the notification message, allowing the user to view the image directly on their phone when they receive it. 

The challenges in this are figuring out how to encode the image when it's sent from the Pi to the website, and also how to make sure the user receives a useful URL as part of the notification. It's possible it'll show the last 5 pictures taken, for example, but we've not yet decided exactly how this is going to work.

Unfortunately Muna remains absent, and we're hoping to see her soon to get her involved.