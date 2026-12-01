# CPU Logic:

## how does the obseravtoin system work

Each bot(cpu) is not a constely running progam, when its time for the bot to make its move, a fucnton will be called, it will look at ceratin game information and bassed on  that seledct its moves and ends. There is no persent memory in the bots, their stats and the stats of the player serve as this memory.

## how obseravtion and chance bassed calcuations work

each bot(CPU) has a weight for each move, from 0 to 100 

The bot then randomly chooses one of its moves using a wieghted random number gernation sytem. Bassed on certian condtions(numbers the stats are at) the bot will adjust the wiehgts of the moves before runnign the random number claucation. The rate and which thse withgt s change can also be dynamic, for example the weight of a move may be increases by +5 for every one point attack stat increse(this is calclualted by looking at the bass stats), but once that stat reaches a certain threshold the wieght of that move increses by +10 each attack stat increse. Addtaionly weight caps may be used on some bots, such as no longer increasing the weights once the weight is at somehiing like 80. While wrods dsuch as "every time" have been used to describe this funcationaly, just like the purely observation bassed bot logic, obsatvion and chance bots do not have any memory and instead base their calcuations on current stats in compariosn to their orignal values

## The Generic One, Master of None

All chooses moves entrily randomly.

## Speedster the Living Rapid
Observation bassed: raise speed stat, atack with ripple, repate this till speed stat has reasched a chosen threshold, then swith to using Tsunami

Chance and obstervatoin: Foucns has a weight of 50 and soft and wet hase a weight of 20, both atacking moves haht of five. For every 20 increase in the agility stat increase the weight of soft and wet by 10,  ripple by 20, and Tusatmei by 10. One the wiehgt a weigof ripple is 90 or more increse soft and wet and tusnemia wieght by 20 each stat increase and stop increasing ripples. Once soft and wet has a weight of 80 stop increasing its weight.

## Golem Earth's Protector

Observatoin bassed:

 Intimidtae, pebble toss, intimedate(knows which step its on by looking at stat changes), then bulk up, then randomly alternat between boulder basj and pebble toss for the rest of the match

 Observastion and Chance bassed:

 with no stat changes present have all mvoes have a werigh of 10 except bulk up which would have a priory of 50. After the stat changes of bulk up have been detected lower its weight to 10 and increase all but Boulder Bash to 50. Bassed on the opponets stats once their alteartion is 30 less or lower(equivlent to 6 pebble tosses, 2 inditmatadtes, or some mixture of the two) than change the weight of Boulder Bash to 80 adn then keep porgressing thorugh the match wiht no more weight changes until the match is over.

## Druid of the Swift Weeds


Observaton based:
Looks at own stats, if unmoidfied use fast stat changing moves, once the first threshold of stats has been passed move to the medium stat change, once the second stat threshold has been passed move to the long stat change. Once the final threshold has been passed switch to attacking

Observastion and chacne bassed: Looks at own stats, if unmodifed there is a zero percent chance for attacking and the fast stat changing move has the highest percent chance while the other two stat moves have eqaul chances, abotu half of the fst move, bassed on how much the stats have incredade, increse the liklyhod of the meidum and long effects and the attack, but incresaes the liklyhood of attack the most slowly like +1 while the medium is plus 10 and the long is plus five for each stat increase of like 10 or somtingn like that. Once the likly hood of medium has become some number like 80 stop increasing its liklyhood(weight), and instead of increaseing long by five increse it by 10 and attack chance by 10 as well, one the likly hood of long reaches 80 stop increasing its liklyhood, and increse the weight of attacks by 20 from this point forword.


## Inferno the Ash Bringer

Obbservsstoin bassed:

flame on(the bot knows when this has happened by looking at its stats, or in other words if its attack is 90 or greater than its base, and its alteration is 40 less or lower from its base it will know it has alredy done flame on), then from there the bot will randomly choose from the other three moves. 

## Seraphin of Purification

Observation bassed: glow up, blind, glow up, then choose randomly between all four moves

Obseravtoin and chagnce:

Weight of 50 for blind, 50 for glow up, 25 for restraning order, 5 for divine judment. For every increas of 10 to its alteratoin stat t he wiehgt of restraining order goes up by 5(So after using glow up the wiehgt increases by 25), the max weight for restraing order is 75. Once the bots health is  half or lower(250 or lower) the wiehgt of Divine Judgment will be increased to 80.

## Abyssal Trickster

Observation: Get Dirty, Got Your Nose, Manipluate(the bot will know Manipluate has gone off if the opponets permence is 90 less than its ornal value or lower ), Shadow Strike, then from there choose any move rnadmomly

Observation and chance:

Weight of 50 for Get Dirty and Got your Nose, 30 for manipulate, 10 for shadow stike.

For every decrese in you oppoents alteration by 10 increse the weight of Manipluate by 5 and shadow stike by 5. 

The max weight for rmanipluate is 65 and the max weeight for shadow stirke is 70.