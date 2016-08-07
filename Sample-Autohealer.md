### Note: The comparator has to be in "A > B" mode. For this example I choose "A = B" because of ship protection.

## The basic setup
You'll need:
- 1 [[Comparator]]
- 1 [[Effect Station|Effect-Station]]
- 1 [Not Switch](http://starbounder.org/Not_Switch)
- 2 [[Entity Scanner|Entity-Scanner]]

This is this basic setup:
![](http://i.imgur.com/aO9lcQ2.png)

Connections are as follow:
![](http://i.imgur.com/X8PvrrL.png)

 1. Connect the [[Effect-Station|Effect Station]] to the output of the [Not Switch](http://starbounder.org/Not_Switch)
 2. Connect the input of the [Not Switch](http://starbounder.org/Not_Switch) to the output of the [[Comparator]]
 3. Connect the output of the [[Entity Scanners|Entity-Scanner]] in mode "Maximum HP" to the A input of the comparator
 4. Connect the output of the [[Entity Scanners|Entity-Scanner]] in mode "Current HP" to the B input of the comparator
 5. Make sure the Effect Station is in "Heal" mode.

## Finished!

When you've done everything correctly it should heal you when you're not full on health
![](http://i.imgur.com/kp33tgE.png)

