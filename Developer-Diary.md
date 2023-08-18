# Welcome to the Konane developer diary!

I'm using this diary to share the design and development process on Konane, an implementation of the classic Hawaiian game for [js13kGames 2023](https://js13kgames.com/).

## 13 August 2023 - Why Konane?
I heard about this 2023 iteration of js13kGames from the gamedev.js newsletter and was eagerly awaiting the announcement of the theme for this year. While I was waiting, on 8 August 2023, a wildfire started in Lahaina, Hawaii - a charming historical town nestled between volcanic mountain peaks and a calm harbor on the leeward side of Maui. I had fallen in love with this little town on a recent visit. Even with all the tourists infesting the place (myself included), there was a spirit to the place that was undeniable. There was also the history. Lahaina was the capital of Hawaii at one time and the downtown had historic sites everywhere you turned: the huge banyan tree at the center of the historic district, the Baldwin Home, the Courthouse Museum. Samuel Clemens (better known as Mark Twain) had visited Lahaina in the 19th century and stayed in an inn that still stood downtown. I was smitten by this charming little town and the people in it. But, after the wildfire, it was gone. All of it. The historic district was levelled. The Banyan Tree was badly burned, but might survive. Nothing else did, including the people trapped in the fast-moving flames. The death toll is still being determined, but it is already the most deadly wildfire in US history. I was devastated. I wanted to somehow pay homage to Lahaina with my entry in the game jam. It's admittedly a very small gesture, but it felt right to me.

Then the theme for this year's game jam was announced: **13th Century**. What the hell? How could I relate that to my desire to create a game remembering Lahaina? Then, I did some research. It turns out that, according to the most recent radiocarbon dating, Hawai'i was settled by Polynesian explorers in the 13th Century! If that wasn't a sign, I don't know what is.

I decided to implement a game I learned about when I was visiting the Baldwin Home in Lahaina: Konane. Konane is a traditional Hawaiian board game, that is somewhat similar to checkers and was apparently a favorite pastime for the Reverend Baldwin - a missionary doctor who lived in the house beginning in 1835. I was fascinated by the game and read what little I could about it during the trip, even buying a small 6x6 pegboard version of it.

So, there you have it. This implementation of Konane is my tribute to the lives and history lost in the terrible destruction of Lahaina. I hope I can do them justice.

## 14 August 2023 - Summary of rules for Konane

### Rules from the New Venture Games version

The pegboard version I mentioned above was a 6x6 travel version from [New Venture Games](https://newventuregames.com/game/konane/). These are the rules in the printed manual for this version of the game.

#### Game board

Konane is played on square boards from 6x6 to over 14x14. Or rectangular boards of 9x13, 14x17, or 13x20. There are also some other sizes that have been played in Hawai'i, but these seem to be the most common. The board on display at the Baldwin Home was 8x8. A stone game board at the Pu'uhonua o H&omacr;naunau National Historical Park is 10x10.

#### Setup

The game begins with all the pegs (in this version - historically white coral and black lava were used as playing pieces) on the board arranged in an alternating "checkered" pattern of dark and light pegs. Players randomly decide which color to play.

The darker color traditionally starts first and must remove one peg from either the middle of the board, where there are two black and two white pegs diagonally opposite each other, or from one of the corners of the board. 

The player with the lighter colored pegs then removes one of their pegs next to the empty space created by the first player. 

There are now two orthogonally adjacent empty spaces on the board. (This version of the rules misuses the term orthogonal, which mathematically means perpendicular or at right angles. What they mean is that the spaces and in the later rules, a jump, must be in a straight line - not on a diagonal. In fairness to the authors of the rule book, orthogonal is often used to mean non-diagonal moves in board game rules. Apparently they mean moving orthogonally to the edge of the game board - but that is very confusing.)

#### Playing the game

From here on, players take turns capturing each other's pegs. All moves must be capturing moves. A player captures an enemy piece by hopping over it with their own peg orthogonally (again, they mean in a straight line - you actually can't move orthogonally, i.e., make a 90 degree turn, once you've started moving on a given line). Unlike checkers, you can not jump diagonally. The player's peg can continue to hop over enemy pieces but only in the same direction. The player can stop hopping enemy pegs at any time, but must at least capture one in each turn.

Only one piece may be used in a turn and, after the peg has stopped hopping, the player's turn ends.

#### Losing the game

The player unable to make a capture is the loser.

### Rules from the Ka&agrave;hele Hawai'i blog

This version of the rules is from the [Ka&agrave;hele Hawai'i blog](https://www.kaahelehawaii.com/konane-a-hawaiian-board-game/). I highly recommend checking out this article on the blog. There's some very interesting history I haven't included here.

#### Object

The object of the game is to block the opponent from further moves.

#### Play

The board is set long-ways between the players. The lua are loaded alternately with black and white stones, forming a checkerboard pattern.

One player picks up an &igrave;li&igrave;li of each color and holds one in each hand behind his or her back. The other player chooses a hand – hema (left) or &agrave;kau (right). The &igrave;li&igrave;li are replaced. Black goes first.

Black removes an &igrave;li&igrave;li either from one of the centermost lua, one to its left or right, or from a corner. White must now select an adjacent &igrave;li&igrave;li to remove.

Black will now holo (travel), or konene (move by jumping) and &agrave;i (eat) a white piece – removing it from the board. White will do the same. Play alternates.

When jumping to &agrave;i (eat/remove/capture) an opposing piece, the move is made forward, backward, left, or right. No turns or diagonals are allowed. Kaholo (consecutive jumps) are allowed, as long as they are in the one direction, but there must be a place to land after each ai – between each opposing piece. Once they have been eaten, the pieces are removed from the board.

The opposing player, if the previous move allows, may ku&igrave; (strike back) by responding along the same row or column by jumping and eating the piece which just made the capture(s).

The first player to be unable to move is make (dead) and loses. The player who still can move is the &agrave;i honua (land eater).

### Other rules

A web search will return almost as many versions of the rules as there are sizes of Konane boards, but the rules I've included here seem to be the most common format.

## 16 August 2023 - Program design: board state

To keep track of the current state of the board, both for game logic to determine legal moves and for rendering the game board on the webpage, I want to use a simple representation that is also space efficient. While it is true that arrays are a very inefficient data structure in JavaScript (something I may want to revisit later), from a static code size perspective (which is what is being measured for the js13kGames competition), a non-sparse 2D array is pretty code efficient. The approach I decided on is to represent each hole on the board with a 2D array of the board size (6x6 to start with, with larger user-selectable boards added after I get the logic and rendering code working). Empty spaces are represented with a null value, the presence of a black stone with a 0, and the presence of a white stone with a 1. I chose 0 and 1 to represent the two colors of playing pieces since I think it will simplify keeping track of player turns and black starts first.

Using this design, the initial board state will look something like this:

0 1 0 1 0 1  
1 0 1 0 1 0  
0 1 0 1 0 1  
1 0 1 0 1 0  
0 1 0 1 0 1  
1 0 1 0 1 0

One possible opening position would look like this:

0 1 0 1 0 1  
1 0 1 0 1 0  
0 1 &ensp; &ensp; 0 1  
1 0 1 0 1 0  
0 1 0 1 0 1  
1 0 1 0 1 0

## 17 August 2023 - Program design: Game loop

The game loop should be pretty simple for this game. Here's some pseudocode for my initial game concept.

&emsp;get board size (will be 6x6 for v1)  
&emsp;player chooses color (will be two-player game for v1 - AI will be added later)  
&emsp;set active player as black  
&emsp;while game not over:  
&emsp;&emsp;check for available moves for active player  
&emsp;&emsp;if no moves:  
&emsp;&emsp;&emsp;set game over to true  
&emsp;&emsp;&emsp;set inactive player to winner  
&emsp;&emsp;else:  
&emsp;&emsp;&emsp;get move from active player  
&emsp;&emsp;&emsp;check legality of move(s)  
&emsp;&emsp;&emsp;update board state  
&emsp;&emsp;&emsp;set other player to active player  
&emsp;prompt player to replay



