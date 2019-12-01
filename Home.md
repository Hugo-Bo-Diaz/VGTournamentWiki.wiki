# Welcome to the videogame tournament simulator!

In this game you'll take the role of a main torunament organizer and run an event and manage how the money from entrants is spent, wether that'd be by hiring more people to help or more technicians, buying more setups so that the capacity of the tournament increases.
Be careful with the bills, every day there is a threat of going out of business if you're not able to pay them!

You'll have 3 different types of agents:
Participants: These are your players, they pay when they play. When they are called for their match, meanwhile they may buy a drink or have conversations with each other

FSM:

![FSM](https://imgur.com/JdH69NW.png)

They will wander around until called and will reset to this state once the match is over, they can interrump all the other BTs and go back to here if there was need of it.

Behaviour trees:

Leaving BT

![Leaving BT](https://imgur.com/J0Ance1.png)

This is a very simple BT, the reason is not on the FSM is for clarity and to not clutter it with such insignificant action as this.

Play Match BT

![Play Match BT](https://imgur.com/qW1M64c.png)

The behaviour tree is self explanatory, when talked to by the TO he will turn around and "pay attention" then he'll go to the setup assigned, play the match and then go to a home point on the map before starting to wander again.

Wander BT

![Wander BT](https://imgur.com/BKFix0l.png)

This behavour tree has a 50/50 chance of sending the player for a soda can on the machine, as seen on it he would go, drink and come back. If the other 50% chance happened he would wander for a bit before "asking himself" again if he wants a soda.


Tounrament organizers(TO): Their function is to call the players for their match and make sure to take note of the result, even if having a small number of TOs can be beneficial because of lower costs they stress out if they can't take breaks frequently

FSM

![FSM](https://imgur.com/wQ79lno.png)

Similarly to the Participant he will wander until he is assigned a match to call, and is able to cut the tree in the middle of the execution if there was need of it, because of a participant leaving mid BT for example.

Call Player BT

![Call Player BT](https://imgur.com/Wih4e7f.png)

This BT will take the TO to the different players he was assigned, calling them 1 by 1 and telling them the setup they are supposed to play in, after that he will go to his homeplace to wander on his area

Technicians: They'll make sure to install everything you buy and fix any setup or vending machine that breaks down as soon as possible!

Behaviour tree:

![Behaviour tree](https://imgur.com/ubt1OhJ.png)

This behaviour tree will keep the Technic wander in their area until he is assigned a task, in which case he will leave that node of the BT and start his subtree to do what he was order
That tree starts by getting his task details (he doesn't go nowhere he just gets them by the game controller), then he goes to where he is needed, using a switch on the BT (I didn't put it in this scheme since it'd have taken too much space for something that is not much important to know exactly to get an idea of the BT). After that he will go back home and start wandering again

In the most recent build the price for each match can be adjusted to have different effects for the players. We also added the hability to purchase more setups or vending machines to keep your players happy and giving you money 

Current areas:
entrance: where everyone meets up and hangs out before they are called for a match
setups zone: where they play
technics area: where the technics take a rest before going to fix setups
