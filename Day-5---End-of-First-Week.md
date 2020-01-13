There's a lot of progress to report. 

The Raspberry Pi now has two LEDs and a buzzer connected to it, and we've tested they're working correctly. The next aim for Monday morning is to get them working in concert with the motion sensor and camera. The sequence of events should be:
- red LED is always active
- activation button is pressed to make the system ready to use
- motion detected
- red LED off, blue LED on, buzzer sounds
- camera takes a picture
- Pi sends the picture to the website
- blue LED off, red LED on
- button can be used to switch the system off again if needed

The other side of the project has also proceeded. We have a working Rails app deployed on Heroku, with full Travis integration. The Rails app is receiving a picture from the Pi, and displaying it. However, we're having some trouble with getting it to update the image each time a new one is sent - work continues!

The final area is making sure all our own code is properly tested. We're continuing to learn about Python testing and add code. 

We're expecting to be up to full strength with Muna coming in on Monday, ready for the second week. We've got until Wednesday night to add new features, and then Thursday is refactoring, polishing and styling. 