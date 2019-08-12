# voll

voll is a 2D top-down versus game where players fighter using two VRs.

## Game Mechanics Overview

Each stage is a single screen, there is no scrolling. Each character can pick from one of N (6???) VRs, each of which has different strengths and weaknesses.

VRs can move by:

* Walking normally
* Dashing (there is a command pause penalty at the end of a dash)
* Dodging (there is a command pause penalty at the end of a dodge)

### Walking

Walking is slow, but allows a player to aim their shots precisely.

### Dashing

Dashing is fast, but VRs enter auto-targeting while dashing and shots can't be aimed precisely. Additionally dashing has a fixed distance that the VR travels unless canceled. If no weapon has been fired, then a dash can be canceled.

### Dodging

Dodging allows a player to avoid incoming weapon fire (as long as they to fire their own weapon during the dodge). Dodging is only effective for $SOME_FRACTION_OF_A_SECOND.

VRs have the following stats:

* HP
* VA (armour)
* Speed
* Dash speed

VRs each have three weapons:

* Left
* Right
* Center

Each weapon can be modified by triggering while:

* Dashing
* Dodging

Core combat mechanics are based around, different general categories of weapons:

* Close combat
* Area of effect
* Long range

### Close combat

* Dodging?
* Locking on?
* When does CC become available?
* Dash-CC?
* Circle-strike?

### Area of effect

* Nullifies long range
* Doesn't do much damage, but depletes VA?
* Can only be dodged if dodge ends outside of AOE area.

### Long range

* Homing?
* ???