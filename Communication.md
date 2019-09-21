Client and Server communication made via websockets.
A reasponsible class is a server.Command

### server.Command
This class holds all the action results per turn.

Each results has their own keys that exact match with in the client.

Some results might be contain multiple result item so the client will understand its a multiple action. so client's Playback.js will play them together. 

for example "giving +1/+1 to all friendly creatures" playback must be simultaneously.

another example, attacking has 2 separate results.
- first move attacker to the target (key:"attacked")
- then show damage attacker made and show damage target made (key: "list") 2 separate "health_decreased"

You can debug server's console log and client's browser javascript console.

