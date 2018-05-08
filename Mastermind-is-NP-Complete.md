
# Mastermind is NP-Complete
![](http://www.retroland.com/wp-content/uploads/2011/05/Mastermind.jpg)

Image Reference: www.retroland.com/wp-content/uploads/2011/05/Mastermind.jpg

## Link to the Paper
https://notendur.hi.is/hh/kennsla/rrr/h06/mastermind.pdf

## What is Mastermind
https://en.wikipedia.org/wiki/Mastermind_(board_game)

Above is a link to the wikipedia page, which gives a more comprehensive overview of the rules and variations of Mastermind.
Generally, there are two players: the codemaker and the codebreaker. The codemaker come up with a code of colored pegs. The possible colors and exact length of the code is a known. The codebreaker is responsible for guessing the code. Every time the breaker makes a guess, the maker gives clues to indicate how close the guess is. The clues are in the form of black and white pegs (or any two colors that are NOT options for the solution to the puzzle). For every element of the guess that is the correct color and location, the maker gives a black peg. For every element that's the correct color but the wrong location, they give a white peg. Gameplay looks as follows:

![](https://upload.wikimedia.org/wikipedia/commons/2/2d/Mastermind.jpg)

In this image, the code made by the codemaker is at the bottom, and red pegs are used instead of black.

Image Reference: https://upload.wikimedia.org/wikipedia/commons/2/2d/Mastermind.jpg

## About the Problem
Analyzing this problem has implications about the computation complexity of Mastermind and other, similar game like Mindsweeper and Man-Jongg. The authors pointed out that determining if MSP is unique is an computationally difficult as finding the solution to the puzzle itself. Puzzles that have a lot of unique solutions make puzzles interesting and versatile; it's why we love playing them so much. 

Our project focused on proving that the board game Mastermind is _NP_-Complete. More specifically, we’re looking at the **mastermind satisfiability problem (MSP)**; the satisfiability problem, as stated in the paper is, “a decision problem: given a set of guesses _G_ ⊆ _N_ and their corresponding scores, is there at least one valid solution?” In other words, we’re trying to determine if the problem is decidable in a certain number of guesses. _G_ is the set of all possible guesses with their scores, and _N_ is each single guess with its score.

The problem is considered decidable if there is a possible solution that we can reach. The goal of the paper it to prove that this problem is _NP_-Complete, which we know consists of two steps:

1. Proving it's in _NP_ (verifiable in polynomial time)

2. Proving it's _NP_-Hard.

## 1. Proving it's in _NP_
"It is apparent that the validity of a solution for an instance of MSP can be evaluated in polynomial time, because checking a satisfying peg configuration is as easy as matching the pegs against each guess."

The author is saying that MSP is in polynomial time because all you're doing is checking each guess. For each guess on the list of guesses in MSP, you check the peg configuration.

## 2. Proving it's _NP_-Hard
The meat of the paper is about proving that the problem is _NP_-Hard, and the authors did this by a reduction to vertex cover. We may remember vertex cover from assignment 7- a vertex cover consists of a subset of nodes where every edge in the graph touches at least one of the nodes.

![](http://mathworld.wolfram.com/images/eps-gif/VertexCover_1000.gif)

Image Reference: http://mathworld.wolfram.com/images/eps-gif/VertexCover_1000.gif


First, the paper creates variables _l_(position) and _k_(color). In translating an instance of vertex-cover problem to an instance of MSP, we needed to define the following: 

_G_ = (_V, E_) (graph with the vertex cover in it)

_κ_ (color) = #_V_ + #_E_ + 2 (all the vertices and all the edges plus 2 control colors, _Y_ & _N_)

_l_ (position) = 3 + 2#_V_ + #_E_

The problem had a series of constraints, and we can equate a constraint to a guess in MSP. The paper uses the following 4 guesses (constraints) to create the reduction:

	Quick note: the guesses are scored as (number of black pegs, number of white pegs)

1. Guess: (_N….N_) Score: (0,0)- Ensures control color _N_ NOT in solution

2. Guess: (_Y,Y,Y,N….N_) Score: (3,0) - This means that the first 3 locations in the solution must be the control variable Y (because we know N is not in the solution at all)

3. Guess: (_ei , a, b, N, N, . . . , N_) Score: (0,2) _ei_, _a_ or _b_ in solution because each edge in solution & touching at least one vertex also in the solution

4. Guess: (_Y, Y, Y, v`1, v2, v3, . . . , v#V , N, N, . . . , N_) Score: (3,_n_) -inputs every vertice in G as a guess… returns score of (3,_n_) ---only n vertices in solution

The point of the reduction is to prove that the vertex-cover problem (VCP) can have a solution if and only if the MSP also has a solution within the VCP. We need to use the constraints above to encode an instance of a vertex cover to an instance of MSP. If we’re starting with the graph, _G_, then _W_ represents the list of vertices in the vertex cover. By the fourth constraint, we know that there will be _n_ vertices from the list of all vertices, _V_, that are in _W_. Then, you need to verify that for every edge in the list of edges, _E_, at least one of the adjacent vertices is in _W_. This is true by constraint 3 that for every edge, if you plug in that edge and its two adjacent vertices, the edge and one of the vertices must be included in the MSP solution. By applying these constraints, we show that the vertex-cover problem can be reduced the the MSP problem.

## The Solutions

The solution for the vertex cover problem is a list of vertices in _W_; it is written as:

_W_ = {_w<sub>1</sub>,w<sub>2</sub>,...,w<sub>n</sub>_}

The solution for the MSP problem is a list of potential guesses, one of which must be the actual solution to the problem. Every edge and vertex is encoded as a different color that could possibly be in the solution. It is written as:

(_Y,Y,Y;Y,...,Y_;

_w<sup>1</sup>,w<sup>2</sup>,...,w<sup>n</sup>,Y,...,Y_;

_e<sup>i1</sup>,e<sup>i2</sup>,...,e<sup>it</sup>,Y,...,Y_)

The first section with _YYY_ are three edges that are built into the solution by constraint 2. The following line contains the guesses of the vertices in the vertex-cover. The bottom line contains _e<sup>ij</sup>_, which appears in the solution if and only is {_a, b_} are not both in _W_.  _e<sup>ij</sup>_ is some edge that only touches one vertex of _W_. Either _a_ or _b_ must be in the vertex cover. The _Y_s at the end of the line are used as padding. Our understanding was that these are edges that touch two vertices in the vertex cover.

## Our Assessment of the Proof and Final Thoughts

This paper required a lot of close reading, but the way it was formatted helped us understand how they approached the problem methodically. It began with an overall description of the mastermind. Then, it defined a guess as, _N_, and explained how the scoring works. Understanding the _G_ is the set of all guesses and _N_ is an individual guess with a score was fundamental to our understanding of the proof. Then, the paper defined the MSP problem and launched into the proof.

One of the drawbacks, however; was that the authors glossed over some of the more complicated aspects of the reduction. We spent a lot of time trying to parse the information given, and still it’s not completely clear to us. The paper suggests that an instance of the vertex-cover problem can be encoded as a set of colors, and that an instance of MSP lives within that encoded set of colors. We have trouble understanding the bigger picture of the proof. We understand that MSP is a list of guesses and that the correct combination must lie in there somewhere, but we're still struggling to understand why the characteristics of a vertex-cover are helpful for the reduction. Could the instance of MSP live in a different type of graph like a clique?

The original paper was written by Jeff Stuckman and Guo-Qiang Zhang. This blog post was written by Elizabeth Muirhead and Eleanor Donaher. Elizabeth wrote the section explaining the game play, the introduction to the problem, and the second half of the reduction. Eleanor wrote the portion explaining why MSP is in NP and the first half of the reduction, including the constraints. Both members wrote the final section.  