### Multi Agent Designs

Advantages
- Robustness -> that's nice we can try to use it on eBay
- Scalability
- Reusabality of constituents

Challenges
- Global goals from local actions
- Incentives or credit assignment
- Learning while others are learning  
source: https://youtu.be/yE62Zwhmzi8?t=9m40s

### Multi agent soccer game,
the [paper](https://pdfs.semanticscholar.org/49da/57cf2900cd50d64a6d63d45e1bccd454fcbb.pdf).
Under 5. is explained it makes sense to invert the Gradients for executing boundaries.

# Go AI from Deepmind
The state is the position on the board.  
The output is the move the player made.

They train this from historic data. The resulting network they call Supervised Learning policy network.
Now they can use this network and let it play against itself.

We should probably let it play against the very predictable existing repricer.  
Because that is the environment it will battle.

And only after that self play they have enough self-play data to create a Value Network.
Through regression or classification.

Supervised learning of policy network
- they wanted to imitiate only strong players
- policy network is a 12 layer convolutional neural network
- trainign algorithm is maximising likelihood by stochastic gradient descent
- training data 30 mio positions

Reinforcement learning of policy networks
- training data self play games
- algorithm: maximise wins z by policy gradient reinforcement learning

Reinforcement learning of value networks
training data are those 30 mio games from the previos step
- algorithm: minimise MSE by stochastic gradient descent

They now could use any of those networks and do quite ok.
But they combine the value network and the policy network with a monte carlo tree search.
Also they play a random game till the end.

They frame the upcoming problems as intersection of Game Theory, Machine Learning and Cognitive Science.