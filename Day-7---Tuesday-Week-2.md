We're coming towards the end of the project, so here's a status update.

The big issue we've had is trying to sort out authorisation on our website. At the moment, we've had to disable a feature that'd mean you could only see the Security Feed images if you're logged in, as it's stopping the Pi from being able to send the images over. The Devise Gem in Rails can apparently spot an auto-generated log-in, and rejects it. Liat, Topher and Shubs have all been working on it since Friday, and we're giving it one last show on Wednesday before giving up on the idea. 

However, we've achieved a lot of other work. The website is now properly styled, we have tests for both our Python and Rails code, and the Raspberry Pi now has a lights-and-sound element. The LEDs on the Pi light up to let you know when the code is running, and when it's stopped, along with the buzzer sounding. 

The website also auto-refreshes every few seconds, looking for a new picture to display, and we have control over how many pictures are displayed. 

Wednesday is the last day we're able to add new features, so we're working on polishing everything we've got. We're also shooting a short video clip today ready for the presentation, and preparing ourselves for Friday's Demo Day. 