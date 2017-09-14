[Diagram](https://github.com/Schmel924/LCS_Flow/blob/master/Item_class)

It shows us that item class and his subordinates were given some thought.  
Not depended on anything. Nice. Except XML.   
But **WHY** it is doubled in type and actual object? As of 14.09.2017 i don't know.

## Obvious questions:  
1. Why the heck? Doubled i mean
2. AttackSt seems significant to me. Why it is invoked only once? can anything be changed? Is it really needed structure?
3. String& ??? Is it something written over std::string? That typedef should be perished.
4. XML interface. Again.
5. Weapon usage of clips. Should read into it a bit more.
6. Armor conseals weapons. Should read into it a bit more.

## Ad. Info
### Depends on:
* Visibly nothing
### Non-transparently depends on
* Cmarkup class for XML
### Is dependence for:
* [[Creature|Creature_class]] class (uses weapon armor clip)
* presumably a lot
