$${\color{aquamarine}Autobuild\ Help}$$

For your props, all you need to do is mark down the color, the origin( where the prop is ), and the angles of them. You also need to number each of your props and give a small name that will be used through the entire autobuild. To start with props, please use the FORGE config. you can use // at the end of text to tell me what you're trying to do if you're confused with something anywhere. If ANY color is ABOVE 255, please FIX IT! You don't have to, but lets say Red is 265... it is actually 15 because 255 is the max, so it rolls over.

$${\color{aquamarine}Props}$$

Autobuild // This must be here as this means HEY! This is a prop!

(

1 // 1st prop

Muffin // Muffin. Will never change through the entire autobuild

"5Ap5" // This is the prop. When you spawn a prop, it will show this

"-5733.97 7123.38 292.031" // Origin/Position

"15 255 255" // Color

"0 270 0" // angles

)

>[!IMPORTANT]
> cAsInG MATTERS! if you do autobuild instead of AutoBuild, it will BREAK!
> However... things inside "" don't matter. you can do "5ap5"

Autobuild

(

2

Muffin

"5Ap6"

"-5669 7253.57 292.031"

"15 255 255"

"360 0 0"

)


It can also be written like this.

Autobuild
(
3
Muffin
"5Ap5"
"-5669.2 7436.84 292.031"
"15 255 255"
"360 0 0"
)

That's pretty much all you have to do for props.

$${\color{aquamarine}Triggers}$$

TriggerSpawn

(

1

Muffin

"Trigger_Multiple"

"2524.078613 555.151672 128.054276"

"50 50 100" 

)

As you can see, the number went back to 1, and it is still Muffin. As of now, you can only spawn in trigger_multiples. So you have to put Trigger_Multiple there, and the origin, and then how big it is ( 50 50 100 ). Please use the TEXT MENU Config for this.

>[!IMPORTANT]
> Triggers will not do anything WITHOUT editing their Keyvalues
> Please see ### [Entities]( https://github.com/BurningSunFlare/Vappy-Binds/wiki/Entites )
