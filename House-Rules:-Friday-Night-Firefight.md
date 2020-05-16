Armour Diminishing Returns
----

In the default rules with Proportional Armor, layering light armour basically gives you free Stopping Power points.
You can easily concoct armour combinations where the aggregate SP is greater than the sum over the layers.

We will calculate aggregate SP as follows:

1. Sort your SPs from largest to smallest.
2. Each additional position in the list halves the effective SP of that layer.
3. Add the effective SPs.

### Example

Herman the Tank wants to layer a Kevlar Shirt, a Door Gunner's Vest, and a Heavy Leather coat.
These items have SPs of 10, 25, and 4 respectively.

1. Put them in order: `25, 10, 4`.
2. Calculate their effective SPs: `25, 10 x 0.5, 4 x 0.5 x 0.5 = 25, 5, 1`.
3. Add the effective SPs: `25 + 5 + 1 = 31`.

This is actually a bit more than if you follow the standard rules;
On the other hand, two layers of heavy leather only give SP 6, not 9 ...


Vehicle Combat Clarifications
----

### What is the Safe Speed?

The rules increase difficulty for speeds which are multiples of the vehicle's "safe" speed.
However, the safe speed is never actually specified.

We will assume for most vehicles that the safe speed is one quarter of the maximum speed.

Note that if fixed-wing aircrafts drop to below half their safe speed, they stall.


### Taking Damage

Damaged vehicles are slower and harder to control.

Divide Structural Damage Points (SDP) into four damage tiers: Light, Serious, Critical and Junk.
Each covers one quarter of the total SDP.
(Round thresholds up to the next integer.)

Light damage has no effects on speed or manoeuvrability.
Serious, Critical and Junk levels each reduce the maximum speed by a quarter and add +5 Difficulty to Control Rolls.

This scaling does not affect the safe speed.

If characters are wearing seat belts, they only take one quarter of the vehicle damage, not one half.
It takes an Action to get in and out of a seatbelt.


### It's All Relative

We calculate total Crash/Ram dmg as `(Relative Speed/10)D6`.
Relative Speed, meaning a head-on between two vehicles each travelling at 50kph is equivalent to a 100kph collision.

This damage is then shared between the parties in the collision according to their relative masses.

Common vehicle masses [1]:

* Small Sized Cars:  1200kg
* Midsized Cars: 1600kg
* Large Sized Cars:  2000kg
* Small Trucks/Light SUV: 1500kg
* Midsized Trucks/Heavy SUVs: 2400kg
* Large Truck or APC:  3000kg (or more)

[1]: https://mechanicbase.com/cars/car-weight/

Eg: suppose we are in a 1600kg sedan travelling at 100kph, and hit an 80kg pedestrian standing still.

Damage is a total of 10d6; we roll 38.
The sedan has about 95% of the mass, so deals `0.95 x 38 ≈ 36` damage to the pedestrian.
The sedan also takes about 5% of the damage, i.e. the remaining two points.

Unless they were heavily armoured, the pedestrian takes a mortal wound and will soon die without medical attention.
Meanwhile, the sedan can drive off sporting some incriminating cosmetic damage.

If, instead of hitting the pedestrian, we hit a parked sedan of the same size, 19 damage would go to each vehicle.
This deals a Serious wound to any passengers who weren't wearing seatbelts, and is also Serious damage to the vehicles themselves.

Objects planted firmly to the ground, such as trees or walls, have an effective greater mass up to 100x their SP.
Eg, a tree with SP 30 can have an effective mass equivalent to a large truck.

Some objects have effectively infinite SP.
A plane crashing into a mountain at 200kph will take 20D6 damage all by itself.
