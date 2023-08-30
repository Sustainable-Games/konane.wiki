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

## 17 August 2023 - Program design: game loop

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

## 19 August 2023 - Implementation: file size tests

In the [GitHub Tips and Tricks article](https://github.blog/2018-08-09-create-a-13kb-javascript-game-in-30-days-with-js13kgames/) linked from the js13kGames website, one of the suggestions is to keep all your code in a single file (inline styles and scripts) and then minify before submitting your entry. I'm the kind of developer who really likes to organize their code and keep the elements of the program separate, i.e., putting JavaScript into a _scripts_ directory, putting style sheets in a _styles_ directory, and putting images and subpages in their own directories. It makes it easier to work with the code as your code base gets larger. (And I really don't like inline styles and scripts, unless they're absolutely necessary, or there is only one line in an otherwise pure HTML website.)

So, I was curious how much of a difference there would be in the size of the projects between a flat file, separate files, and separate files in their own directories. I decided to do a test using the MDN [2D breakout game using pure JavaScript](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript) tutorial - a tutorial that just so happens to have been created by Andrzej Mazur ([end3r on GitHub](https://github.com/end3r/)), the creator of the js13kGames.

The final project file (lesson10.html) is a complete implementation of the Breakout game described in the tutorial. All of the CSS and JavaScript code is inline. I put the file in its own directory; tested the code to make sure it worked with the single, standalone file; and measured the size of the file and the space occupied by the directory containing the file on a Windows 11 machine. The file was 5.36 KB and the directory containing the HTML file occupied 8 KB on disk. (This latter number isn't as important since you would only submit the HTML file for the competition, but it does provide a good way to compare to a directory with multiple subdirectories.)

Next, I cut and pasted the CSS and JavaScript code into separate style and script files in one directory. The HTML file was 323 bytes, the CSS was 127 bytes, and the JavaScript (the majority of the code) was 4.4 KB. The directory still occupied 8 KB on disk. If you're doing the math in your head, you may notice that this means the separate files totaled to 4.8 KB - less than the single HTML file. (I'll be honest, I'm not sure why that's the case.)

Finally, I put the style and script files in their own directories. This made the HTML file slightly larger at 338 bytes, because the directory names had to be included in the links to the new directories. The other two files remained the same size, since they were exactly the same files used for the separate files example. The big impact from the addition of the directories was that the space on disk was now 12 KB, so the addition of the two directories apparently crossed over a memory allocation boundary in Windows and added another 4 KB block of memory to the project. The allocation would probably be different on Linux or Mac OS, but it is obvious that separate directories add more overhead.

I'll admit that I was surprised that separate files in a single directory appear to require less storage space than a single file. I would anticipate some slight variances because of differences in the style and script tags, but not as large as I saw in the test. Perhaps this is more Windows weirdness. However, this did make me feel comfortable with using separate files in a single directory since there is definitely no difference in size and perhaps the payload is actually smaller. We'll see if I regret this decision when it comes time to minify the code.

## 29 August 2023 - Implementation: Rendering Konane boards

As mentioned earlier in the history of Konane, the board sizes and board shapes were not standardized. A few common patterns emerged: square boards often (but definitely not always) had even numbers of rows and columns, while rectangular boards often had an even number for one direction and a prime number for the other. Frequently, the prime number was the long side of the rectangle (but again, not always).

To make rendering easier on the canvas, I've decided to use a square canvas size to render four possible square boards, These are the most common board sizes for modern Konane boards. The boards are 6x6, 8x8, 10x10, and 12x12. The advantage to limiting the size and shape of the board is that the size of the canvas can be fixed and the hole sizes adjusted to fit.

The holes are rendered in a square with padding around the hole. The formulas for calculating the dimensions of the holes are:
```
x = canvas.width / numHoles;
y = canvas.height / numHoles;
p = x * 0.1;
d = x * 0.8;
```
where _x_ is the width of the square containing a hole, _y_ is the height of the square containing a hole, _p_ is the padding size around the hole, and _d_ is the diameter of the hole. To make the board look more centered, it might be desirable to expand the height and width of the canvas by _p_ after the calculations have been completed.

