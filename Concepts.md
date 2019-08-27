# Concepts

Obviously this is going to be a game. It will be multiplayer, web-based, with a rich client experience. I don't want to use any plugins like Flash or Silverlight. The [client side](Client-side) will be javascript/jQuery based. Communication with the server will come via XmlHttpRequests along with some sort of abstraction layer over web sockets, Comet or long-tail AJAX. Data exchange will be done with [JSON](http://www.json.org/) for compatibility and efficiency purposes.

## Gameplay

Players will visit the root address of the game and they will be prompted to log into an existing game or start a new game. Upon starting a new game they will be asked to choose a character type and name.

This is where is gets a bit hazy for me. I would like other human players to join the party, but I'm not sure how they would do this from a user experience. Would people starting new games be slotted into other people's new games on an availability basis? I don't mind a single person party idea, and one thought was that the game could be multiplayer, but wouldn't have to be. So if you had some friends to play with, you could have a named/closed party to invite friends to.

**Other important questions:**

 * Would the party members move independently of each other? Or together like in the early FF games?
 * Should party members maintain their own inventories of money/items/weapons etc? I'm thinking yes.
 * Can a party play without all of its members present? I'm thinking yes.
     * If so, what happens if a party member comes online mid-battle? When walking around?
     * If not we seriously impede game play, especially if we support randomly built parties.
 * More of a storyline question, but what type of genre will this be. My bias was a swords and armour with magic type of tale, ala. Final Fastasy. However, if it make more sense based on some of the questions above we could go with something else. Maybe something with teleportation. :)
 * Again story related, will this be a linear game?

I think perhaps it is best to keep things simple since this is mostly a fun learning exercise. But sometimes simple is harder to do and still have things make sense.