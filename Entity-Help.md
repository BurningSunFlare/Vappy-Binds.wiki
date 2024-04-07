$${\color{aquamarine}Entity\ Help}$$

First things first. Make sure you get your Code Helper!

![!](https://github.com/BurningSunFlare/Vappy-Binds/blob/main/AutoBuild/Code%20Help.png)

here you scroll down and up and it will tell you what to put for you. Now let's modify let's say a trigger. First let me spawn the trigger.

$${\color{aquamarine}The\ Trigger\ Spawn}$$

TriggerSpawn

(

1

Muffin

"Trigger_Multiple"

"2624.078613 555.151672 128.054276"

"50 25 50" 

)

$${\color{aquamarine}Editing\ Entity}$$

okay, now lets edit it. I will now use the code helper to help me put things where they go

![!](https://github.com/BurningSunFlare/Vappy-Binds/blob/main/AutoBuild/Code%20Help2.png)

so this will look like

EditEnt

(

1

Oput.onstarttouch

Option.pcc

Cmd.ammo

SP

0

)


Note that in the pic the number 4 doesn't actually matter to put here, it's just telling you which option you have there. This trigger will give us ammo with 0 delay (Instantly)

NOW, what's great about this, is that we can actually add MULTIPLE things to this! That number 1 in EditEnt just means what entity to modify. so if you have a trigger that is entity 36, you would put 36 there instead. Let's show how to put multiple in one now.

EditEnt
(

1

Muffin

Oput.onstarttouch

Option.pcc

Player.gravity

0.5

0

)

Now, we will get ammo AND half gravity! That's literally it. It's that simple. Please note that things like gravity will stay permanently until on a ladder OR until you include a way to reset it! with trigger, I recommend to use Oput.onendtouch and set the gravity to 1. That way when you leave the trigger, it will reset your gravity back to 1! This can be used to make you low grav in certain areas ONLY. Here's an example

EditEnt

(

1

Muffin

Oput.onendtouch

Option.pcc

Player.gravity

1

0.02

)

So, now we get ammo, low gravity, but when we exit the trigger, we will reset our gravity back to normal. I recommend a delay when exiting with this because if you somehow enter and exit really fast, you'll be stuck with the low gravity.

$${\color{aquamarine}Gravity\ For\ Non\ Triggers}$$

For things that AREN'T triggers, you can instead add a delay! let me show you how this is done


EditEnt/EditProp

(

69

Muffin

//OUTPUTHERE. This can be whatever here like Oput.ontakedamage or whatever the code helper shows here

Option.pcc

Player.gravity

0.2

0

)

EditEnt/EditProp
(

69

Muffin

//OUTPUTHERE. This can be whatever here like Oput.ontakedamage or whatever the code helper shows here

Option.pcc

Player.gravity

1

3

)

So in this example lets say we are using EditProp ( this isn't done yet ). Lets say for the output we are using Oput.ontakedamage. When we shoot the prop, we will have low gravity(0.2) instantly (0). Now in the second part, we will have regular gravity (1). after 3 seconds (3).