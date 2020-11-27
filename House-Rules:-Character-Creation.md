Table of Contents

* [Who you are playing](#who-you-are-playing)
* [Stat Modifications](#stat-modifications)
  * [Be Cool](#be-cool)
  * [Bigger Slower Tanks](#bigger-slower-tanks)
  * [Everyone is born 100 percent human](#everyone-is-born-100-percent-human)
* [Character Points](#character-points)
  * [Random Superhuman](#random-superhuman)
  * [Focused Normie](#focused-normie)
  * [Specialist](#specialist)
* [Lifepath](#lifepath)
  * [Origins and Personal Style](#origins-and-personal-style)
  * [Number of siblings](#number-of-siblings)
* [Starting Funds](#starting-funds)
* [Windows of Opportunity](#windows-of-opportunity)


Who you are playing
----

You all work for Troubleshooters, an SME (small-to-medium-sized enterprise) that solves problems for people.
Whether it be leaking taps or inconvenient corpse disposal, no job is too big or too small for Troubleshooters.

(Think Jim's Mowing + Joe's Cleaning Agency from _Nekromantik_ + Ghostbusters + "Mr Wolf" from _Pulp Fiction_.)

Troubleshooters employees come in all shapes and sizes.
Here are some suggestions for how various Roles can get hired and keep the boss happy:

* **Cop**: Troubleshooters is expanding into private investigation services for insecure lovers and corporate douchebags.
* **Corporate**: Troubleshooters is pleased to offer bespoke consultancy, auditing and accounting services to larger players.
* **Fixer**: It's right there in the word troubleshooter. You, uh, "fix" things.
* **Media**: Online presence is the way of the future. The boss wants you to make EweTube videos so that the sheep know who to call.
* **MedTech**: TraumaTeam got in the game early, but Troubleshooters still wants to play doctor.
* **Netrunner**: We also fix computers. Oh, you can do remote reconn and get us around "malfunctioning" security equipment? That could be handy too.
* **Nomad**: Troubleshooters has a small fleet of vehicles suitable for different jobs. Someone has to drive them.
* **Rocker**: Troubleshooters needs a new corporate jingle. You can also help people with audiovisual tech, event management and security, EweTube videos, and creating distractions.
* **Solo**: It ain't easy fixing problems. Make sure we're not disturbed when we're trying to work.
* **Techie**: The heart and soul of Troubleshooters. It's getting more corporate these days, but it all began with a simple desire to offer a variety of trade services under one umbrella.


Stat Modifications
----

### Be Cool

The COOL/WILL stat is now more useful.

With high willpower, you can more easily claw your way back from death:

* When Dying, your Death State increases every CL/2 turns, instead of every thirty seconds.

With high COOL, you are more resistant to the trauma of cybernetic augmentation;
low COOL implies a tendency towards neuroticism.
Humanity Costs are modified by COOL like so:

* 1:    2x
* 2-3:  1.5x
* 4-7:  1x
* 8-9:  0.75x
* 10:   0.5x


### Bigger Slower Tanks

In the default rules, your `REF` is reduced according to the amount of armour you are wearing.
By this reckoning, the most heavily armoured characters also need the highest REF;
there is no regard for the character's physical size.

We will modify Encumberance Values (EV) according to Body Type:

* 1:    2x
* 2-3:  1.5x
* 4-7:  1x
* 8-9:  0.75x
* 10:   0.5x
* 11+:  0.25x

Furthermore, rather than calculating Effective REF as `REF - EV`, we will use `REF x (10-EV)/10`, i.e. REF is scaled rather than simply subtracted.
Thus a character with low REF can still wear a significant amount of Armour, whereas a character specialising in high REF may prefer to eschew armour.

(Round the final scaled `REF` up so that very light armour doesn't impose an immediate encumbrance hit.)


### Everyone is born 100 percent human

The default rules encourage maximising EMP whenever you want to play heavily cyberred characters [[1]].

[1]: https://forum.rpg.net/index.php?threads/cyberpunk-reduced-humanity-cost-for-cyberware-in-cyberpunk-2020.588355/

Instead of that, every character begins with 100 Humanity, and EMP is scaled by Humanity/100, round down.

Eg, if you have EMP 5 and Humanity 85, you have an effective EMP of 4, because `5 x 0.85 = 4.25`, which gets rounded down to 4.


Character Points
----

We use three methods for generating stats:

* "random superhuman": increased average score, but no choice about ordering.
* "focused normie": bell-curve of scores, plus order choice.
* "specialist": like focused normie, but more extreme variety of high and low scores.

Each method offers re-roll conditions, so you don't end up with an exceptionally weak character.
You will also have the opportunity to boost stats by expending a Window of Opportunity (see further down).


### Random Superhuman

For each stat: keep the best three from 4x d4, then subtract 2 from their subtotal.

Eg suppose you roll:

```
2 4 3 2
```

The best three are `2 4 3`, for a subtotal of 9.
Subracting 2 gives a final stat of 7.

Reroll conditions:

* The number of stats equal to 8 or greater does not exceed the number of stats equal to 3 or less.
* The total over all stats is less than 55.


### Focused Normie

Roll 3d4 - 2 for each stat; reorder as desired.

Reroll conditions:

* The number of stats equal to 7 or greater does not exceed the number of stats equal to 2 or less.
* The total over all stats is less than 45.


### Specialist

Roll 1d10 for each stat; reorder as desired.
(This is similar to the default method in the core rules.)

Reroll conditions:

* The number of stats equal to 8 or greater does not exceed the number of ones.
* The total over all stats is less than 45.


Lifepath
----

### Origins and Personal Style

You can just choose the outcomes here.
Sticking to the default lists is not required, so long as it makes sense.


### Number of siblings

The distribution given in the core rules is a bit wild.
You're as likely to get 6 or 7 siblings as one or two.
You're also more likely to be an only child than to have one or two siblings.

Use the following system instead:

* 1:   only child
* 2-3: one sibling
* 4-6: two siblings
* 7-8: three siblings
* 9:   four siblings
* 10:  more than four (reroll on the next list)

* 1-4: five siblings
* 5-7: six siblings
* 8-9: seven siblings
* 10:  more than seven (reroll on the next list)

* 1-4: eight siblings
* 5-7: nine siblings
* 8-9: ten siblings
* 10:  choose a number greater than 10 (or continue in similar fashion until you stop rolling 10s)


Starting Funds
----

Since you're already happily employed with an inclusive and future-looking startup, don't worry about rolling for unemployment.


Windows of Opportunity
----

Every character gets three Windows of Opportunity: extraordinary points in their life which resulted in a significant benefit.

Each Window of Opportunity grants one of the following effects:

* Extend initial length of employment by one month.
* Add +1 to any stat.
* Add +2 to any skill.
* Change one Lifepath roll.

You can't use Windows of Opportunity to boost stats or skills beyond 10.
