Hello, so first of all a couple of assumptions and a little walkthrough through my approach :)

- match lifecycle: In progress -> Finished
- each match should be uniquely identified, simple autoincrement id will be enough
- only score is important for us, we ignore time, cards etc...
- what git branching strategy should I use? As it is simple library hence I assume some lightweigh flow with descriptive PR's will be enough, use rebase for clean git history
- keep track of only active games
- initial score is 0-0, even in scenario in which there is some outage on our platform during which a game is started and score changed
- a Team cannot play itself, and it cannot take part in two games at the same time
- Team A can play Team B multiple times
- should we limit maximum number of simultaneous games? I assume no
- do we use only real world cup countries? How do we obtain info about starting matches? Do we obtain it from some 3rd party? I assume all starting matches have correct names
- score is non-negative whole number and  can decrease in case of VAR
- what should happen when attempting to update or finish a nonexistent match? -> error
- what should happen when attempting to update or finish an already finished match? -> error
- should invalid operations leave the existing scoreboard unchanged? -> yes
- what should the summary return when there are no active matches? -> returns an empty collection of matches
- TODO: specify how we should capture the order in which matches started, simple timestamp? Or something better

Walkthrough:
1. Start a game. When a game starts, it should capture (being initial score 0-0)
   a. Home team
   b. Away Team
2. Finish a game. It will remove a match from the scoreboard.
3. Update score. Receiving the pair score; home team score and away team score
   updates a game score
4. Get a summary of games by total score. Those games with the same total score
   will be returned ordered by the most recently added to our system.

As an example, being the current data in the system:
- Mexico - Canada: 0 – 5
- Spain - Brazil: 10 – 2
- Germany - France: 2 – 2
- Uruguay - Italy: 6 – 6
- Argentina - Australia: 3 - 1

The summary would provide with the following information:
- Uruguay 6 - Italy 6
- Spain 10 - Brazil 2
- Mexico 0 - Canada 5
- Argentina 3 - Australia 1
- Germany 2 - France 2