# Simple war card game

## Game description

The objective of the game is to win all cards.

Single deck is divided evenly among the players, giving each a down stack. In unison, each player reveals the top card of their deck – this is a "battle" – and the player with the higher card takes both of the cards played and moves them to their stack. Aces are high, and suits are ignored.

If a player runs out of cards during a war, that player immediately loses. 

## Classes

The implementation of the game should consist at least three type of class:
* Card
* Deck
* Hand

Each card should have at least two members, the number (1 - 13) and the suit (Hearts, Diamonds, Clubs, Pikes). 

## Flow

You game should include the following steps:

* Generate a deck with 52 cards (13 * 4).
* Shuffle the deck. This can be done by creating a new deck and randomly move cards from one deck to the other.
* Split the cards to two hands.
* Start the game

## Tips

~~~~ Java
int index = (int)(Math.random() * deck.getNumberOfCards()); 
~~~~


