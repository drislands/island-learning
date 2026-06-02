# Islands Learning
My naive attempt at reinventing machine learning. Probably a bad idea.

## The Plan
I saw a post on reddit about the Tower of Hanoi game/puzzle. At some point, I started thinking about machine learning and wondered how one might train a machine to solve the Tower of Hanoi in as few steps as possible.

So my plan is to use only what I "know" about ML to create a machine to do exactly that, without ever directly programming in any kind of algorithm to do so.

I am going to resist looking up specifics about any part of this as much as possible. When I do, I will note it. 

Who knows? Maybe I'll successfully reinvent machine learning from first principles! (Probably not. Should be fun, though.)

## What I "Know"
- The Tower of Hanoi is a game with N disks placed on Y poles. No two disks are the same size. You start with every piece on one pole, and your goal is to move them all to another pole. You can only move one disk at a time. You can only place a disk on top of a disk that is larger than it.
- Machine Learning involves 3 distinct entities:
  - The Training Data. This is data in a form that can only be understood by the Learner. It starts as basically random, and through training, is modified to guide the Learner to make more correct decisions.
  - The Learner. This machine takes the Training Data, and uses that to make decisions about variable input.
  - The Trainer. This machine knows the questions and answers to train on and assigns grades to the Learner based on how correct it is.
- Machine Learning also involves Neural Networks.
- Neural Networks are...nodes...that pass data from one to another through a web of some sort. The data is transformed along the way. This process is how Training Data is generated.

## What am I gonna do?
- Start by building something in Java, since it's what I know best.
  - Make a program that can take the state of a Tower of Hanoi game as input and give a move as output. It should loop until the puzzle is solved, or it has made the same N moves in a row Y times. This program should also take some information as its "training data" to influence how it makes choices.
  - Make another program that provides a Tower of Hanoi game to the first program and accepts the number of moves as the "answer".
  - Somehow modify the training data based on how the second program grades the first program.
  - Run the whole thing a bunch of times, til a version of the training data exists that leads the first program to solve the puzzle in a small number of moves.-
- Maybe also make something in Haskell? I'm learning it now so that could be fun.
