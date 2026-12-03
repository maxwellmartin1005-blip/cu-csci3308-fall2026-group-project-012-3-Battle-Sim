# CPU Logic:

## how does the obseravtoin system work

Each bot(cpu) is not a constely running progam, when its time for the bot to make its move, a fucnton will be called, it will look at ceratin game information and bassed on  that seledct its moves and ends. There is no persent memory in the bots, their stats serve as this memory.


## The Generic One, Master of None

All chooses moves entrily randomly.

## Speedster the Living Rapid
Observation bassed: raise speed stat, atack with ripple, repate this till speed stat has reasched a chosen threshold, then swith to using Tsunami

first  50-50 chance to use Focus or Ripple. After foucous has been used once(deteced by the attack stat being 318 or higher) the bot will then have a 50-50 chance to use Soft and Wet or Ripple. Once sfot and wet has been used(deteced by the defence stat being 237 or lower), the bot will have an equal chacne to use any of its moves for teh rest of the battle


## Golem Earth's Protector

Observatoin bassed:

 Intimidtae, pebble toss, intimedate(knows which step its on by looking at stat changes), then bulk up, then randomly alternat between boulder basj and pebble toss for the rest of the match



## Druid of the Swift Weeds


Observaton based:
Calm(The bot knows this move was played by looking for a permence stat of  278, which is the resulting permence stat of this class after using clam once), the bot then makes a choice between Sprout, Healing, and Total Peace(each have equal odds). Addtianly if the bot's health is ever half(250) or lower it will ignore all other possibelk actions and make a 50-50 choise between Sprout and Healing until its health is equal to, or greater than half




## Inferno the Ash Bringer

Obbservsstoin bassed:

Flame on(the bot knows when this has happened by looking at its stats, or in other words if its attack is 90 or greater than its base, and its alteration is 40 less or lower from its base it will know it has alredy done Flame On), then from there the bot will randomly choose from the other three moves. 



## Seraphin of Purification

Observation bassed: Glow Up, Blind, Glow Up, then choose randomly between all four moves



## Abyssal Trickster

Observation: Get Dirty, Got Your Nose, Manipluate(the bot will know Manipluate has gone off if the opponets permence is 90 less than its ornal value or lower ), Shadow Strike, then from there choose any move rnadmomly

