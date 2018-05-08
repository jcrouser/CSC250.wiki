

# ### Introduction

William S. Moses and Erik D. Demaine of MIT published a paper on the computational complexity of arranging music, which they show to be NP-complete. There are many mathematical questions that can be asked about music, like the edit distance between two songs (are they equivalent or do they merely resemble each other) or the optimal fingering of a guitar piece. This paper tackles the computational complexity for arranging music.  


# ### Constraints 
What exactly does it mean to “arrange” music? Arranging music means modifying a piece of music to fit within the constraints of a given instrument. This is important because it allows a piece of music originally written for a certain set of instruments to be played by another set of instruments. If you hear a pop song from the radio played on the piano or on the guitar, then that means it was arranged. A cappella groups arrange songs so that the instrumental parts can be articulated as vocal parts. Arranging music requires some slight modification because it is impossible for a song to be played exactly the same way after it has been arranged. As a result, there are certain “constraints” the arranger must work within. 
We determine the complexity or “hardness” of arranging music when given two sets of constraints, specific and universal. Specific constraints represent limitations for the artist playing the arrangement, and as a result may be different for different instruments or different artists. These govern limitations such as how fast a series of notes can be played in a given time or the range of an instrument. For example, a violin only has 4 strings, so a maximum of 4 notes can be played at any given time, while a pianist can play 10 notes at a given time. Universal constraints represent the restrictions on arranging music in general. Such restrictions are used to represent desirable properties whenever arranging any song. For example, requiring that the arrangement be recognizable as the original piece is a necessary constraint. Without it, the listener wouldn’t be able to distinguish what song it is. There must be, for the majority of the song, harmonious intervals. This property is called “consonance,” which simplifies to the chords of the song being agreeable or pleasurable to listen to. 


# ### The Proof 

Many reductions showing NP completeness use gadgets, which are subsets of the original problem used to simulate a different problem. Formally, for a reduction A ≤ B, the gadget is an instance of B used to simulate A. In a graph, a gadget can be a subgraph. We know that a problem is in NP if there is another problem in NP that we can reduce it to (as we learned in class). If we can prove that the various constraints to arranging music are in NP, then we can show that the computational complexity of arranging music is in NP. 
We can tackle the consonance constraint of arranging music, as mentioned above, by a reduction to 3SAT. Note that the assumption that P ≠ NP makes this problem not efficiently computable.

![](http://funkyimg.com/i/2G2N4.png)

**Figure 1. Example boolean formula for 3SAT**

![](http://funkyimg.com/i/2G2N7.png)
**Figure 2. A consonance variable gadget.**

![](http://funkyimg.com/i/2G2MH.png)
**Figure 3. An example clause. **


With our consonance constraint in mind, this problem can be shown to be NP-hard by a reduction from 3SAT. Recall that 3SAT is a boolean formula where clauses are ANDed together, where each clause consists of three literals ORed together (see Figure 1 for an example).

Our variable gadget of the consonance arrangement problem is formed by creating two parts per variable: the truth and the false. Figure 2 shows an example where the false part is the variable’s dissonance. Combining three variable gadgets allows us to create a clause gadget, as shown in Figure 3. Evaluating each variable gadget individually allows us to conclude that Figure 3 is a valid solution, as there are no dissonant notes played simultaneously. 

![](http://funkyimg.com/i/2G2MJ.png)

**Figure 4. A score as a 3SAT reduction to a consonance arrangement problem.**

Figure 4 shows us an example 3SAT reduction to a consonance arrangement problem. Where the first four measures are the reduction from 3SAT (1 & 2 initialize the variable gadgets, 3 is the first clause, 4 is the second clause) and the last four measures are valid arrangements to our problem. With such a reduction from 3SAT, we have shown that the consonance arrangement problem is NP-hard. 


In order to prove that this problem is NP complete, we create many clauses (measures) each with a different arrangement of literals (notes). This shows us that the consonance problem of arranging music is in NP. 
Limitation in number of simultaneous notes can also be reduced to 3SAT.  Variable J represents the total number of notes that can be played simultaneously for a given instrument. For any j, we create a variable gadget by adding j − 1 true literals and sufficiently many false literals. Because only j notes can be played, an extra literal automatically makes the clause false. 


### Results

We conclude that arranging music is in NP because we can reduce the problem to 3SAT, which we know is in NP. We can polynomially iterate through notes (aka “truths”) and verify that the constraints are met. In the case that 100% of the original notes are included, the problem is in P, and if none of the notes are included, then the problem is also in P. In these cases you could simply iterate through all of the notes to check. 


### Discussion 


We care about the computational complexity of arranging music because music plays a vital role in our lives. Music lies at the intersection between math and art- what sounds good is in some sense formulaic and mathematically provable, but at the end of the day, there is an arena that is filled only by human perception (such as unique cases where notes that are not consonant sound good together). 
The proof of this paper is interesting in itself, but it also has practical applications. By stating that arranging music is NP-complete, we can prove the same is true for rhythm gaming or even ballet and ice skating. For example, both Rock Band and Guitar Hero are rhythm-based games that require some form of user input, whether it be from a 5-button guitar or a touch on an phone screen. In these scenarios, the instrument the music needs to be arranged for is the fake guitar or phone screen, and the “score” is the original song that one wants to transition to the game. Another example is with ballet or ice skating, where the choreography is the “instrument,” and the “notes” of the song are the dancer’s moves. All in all, there are many practical applications to proving arranging music is NP-complete. 
In this project, all group members read and discussed the article. In terms of the presentation, all members worked on various parts. Dominica and Matty worked on presenting the proof, whereas Ebony focused more on applications. 
