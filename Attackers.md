# Network Mechanics

In "DDoS Defenders," your network is facing a barrage of spam packets to overwhelm your defenses. Each packet carries a "Time To Live" (TTL) counter, a crucial metric dictating its lifespan within your network. Nodes across your domain possess the power to decrement this TTL, a vital tactic to prevent these malicious packets from perpetually congesting the system. Keep a vigilant eye on your network map; any nefarious packet that penetrates to the "core" will inflicts substantial damage.

DDoS Defenders Inc. isn't just thwarting attacks; it's gathering invaluable intelligence. With each packet you successfully neutralize, the company mines a wealth of data. For every digit in the code of a decimated cyber threat, you earn one SAT that can be used to buy various upgrades and equipment. 

## Subtractor Node

The SUB node is the most basic of all node types. In every level, you will almost certainly need at least one of those.

The chip starts as level 1. Each time it operates on an malicious packet, it subtracts 1 from the packet TTL's value. Because there are no negative numbers in this game, an packet with its TTL bellow 0 just disappears. This provide valuable information and you get immediately rewarded by getting a few Satoshi.

## Shift Node

