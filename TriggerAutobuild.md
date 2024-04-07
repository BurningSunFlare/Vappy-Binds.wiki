$${\color{aquamarine}Triggers!}$$

Let's go over the triggers!

Here are the outputs you can modify.

$${\color{aquamarine}OnStartTouch>\ Oput.onstarttouch}$$

This means DO THIS when I TOUCH the trigger

$${\color{aquamarine}OnEndTouch> Oput.onendtouch}$$

This means DO THIS when I EXIT the trigger

$${\color{aquamarine}OnEntireTeamStartTouch> Oput.onstarttouchteam}$$

This means DO THIS when the ENTIRE team (excluding the dead I think) touches this

$${\color{aquamarine}OnEntireTeamEndTouch> Oput.onendtouchteam}$$

This means DO THIS when the ENTIRE team (excluding the dead I think) exits this

$${\color{aquamarine}Wait> Oput.wait}$$

This is a keyvalue that goes with ontrigger. example... if we set this to 2, then every OnTrigger output <Oput.ontrigger> will execute every 2 seconds while INSIDE the trigger. Basically thing of it as a loop, it will keep doing it over and over again

$${\color{aquamarine}OnTrigger> Oput.ontrigger}$$

This means DO THIS while inside the trigger infinitely until exiting with a cooldown of (Wait). Just know that I wouldnt use onstarttouch with delays with this. If you want to use Oput.onstarttouch, please don't use delays. I am also unsure if EVERYONE in the trigger will loop, or if it is just the first person who enters.