# Network Mechanics

In "DDoS Defenders," your network is facing a barrage of spam packets to overwhelm your defenses. Each packet carries a "Time To Live" (TTL) counter, a crucial metric dictating its lifespan within your network. Nodes across your domain possess the power to decrement this TTL, a vital tactic to prevent these malicious packets from perpetually congesting the system. Keep a vigilant eye on your network map; any nefarious packet that penetrates to the "core" will inflicts substantial damage.

Your arsenal includes the indispensable "SUB" (Subtractor) node, capable of "killing" a packet by dropping its TTL below zero. For a strategic edge, you can also deploy the "SHF" (Shift) chip to dilute the attackers' strength, effectively dividing their TTL by 2.

## Subtractor Node

The subtractor is the simplest most straightforward node. It simply subtract 1 to packets that goes through it. 

DDoS Defenders Inc. isn't just thwarting attacks; it's gathering invaluable intelligence. With each packet you successfully neutralize, the company mines a wealth of data. For every digit in the code of a decimated cyber threat, you earn one SAT that can be used to buy various upgrades and equipment. 