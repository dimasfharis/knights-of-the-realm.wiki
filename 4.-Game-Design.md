## Game References
* Balatro
* Slay the Spire
* Tabletop Hero
* Montabi

<img width="660" height="340" alt="image" src="https://github.com/user-attachments/assets/759bc61c-f8f2-4e4b-a149-1cb030174895" />
<img width="660" height="340" alt="image" src="https://github.com/user-attachments/assets/b5efe6a9-3842-49eb-8c45-e3ec53a26b4b" />


## Game Overview & Core Loop
* The game's genre is 2D Turn-Based Deckbuilder
* Player and enemy has maximum of 4 character in a row to be played, and has maximum 7 cards (4 in initial game, 2 picked by player, 2 random)
* Player pick cards maximum to 3 to interact with game world
* The win condition of the game run is when the player success to beat all of the enemy's character, applied otherwise
* Player can draw a new card every stage clear (and can edit the card deck; add, remove or upgrade/combine)
* And the final win condition of the game is when player complete all of the given stages
* Player can start over the game


## Enemy System
* Enemy randomly pick cards to interact with game world
* (optional) enemy has the calculation for the decision it prefer (based on characteristic of enemy, whether it prefer aggressive/defensive type cards)


## Card System
* Initial cards that player/enemy has is 4; 2 is picked, 2 is random. maximum card in deck is 7
* Card can take character data and do something about it
* Card that has been used, go in the stash, can't be used again until all of the remaining cards is used/discarded in stash
* After a run stage, cards can be added/removed from the deck (it's like player's inventory system)
* Cards can be upgraded/combined within specific type of cards