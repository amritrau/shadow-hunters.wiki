# *Shadow Hunters* Online

An online multiplayer implementation of the popular *Shadow Hunters* board game.

## Problem description
*Shadow Hunters* is a board game that is frequently played by our group of friends.  The game itself is deduction-based requiring players to piece together the identities of other players in order to achieve various win conditions.  Due to the nature of a board game, players must be present in one location to play the game.  We hope to solve this problem by enabling anyone, anywhere to play this fun game!

## Motivation
*Shadow Hunters* is a really fun game! It’s exciting to be able to open up more opportunities for people to play it.  The game forces players to piece together information based on limited information.  In real life, this major aspect of the game can be compromised by players advertently or inadvertently making verbal or nonverbal signals.  Porting this board game to the internet also gives us the ability to solve this gameplay issue.

## Audience
The average customer is someone who enjoys playing board games, or online games. In particular, the use case that we are trying to target is the case of a customer who enjoys playing *Shadow Hunters* the board game, but is unable to find enough members to play the game in person, or wants to play with friends who are in a different location. The online application would allow users in any location with internet access to play the game together.

## Functionality
The system will implement the full ruleset of *Shadow Hunters*, which includes: turn based gameplay, where each turn is broken down into actions like rolling dice, drawing cards, activating cards, and attacking other players, all of which will be simulated by the UI and performed on the backend.  Other features are hidden roles, reveals, various special abilities for different character identities, and different win conditions.

## Testing
We will run tests by collecting users who are interested in playing the game, at varying levels of familiarity with the game rules and game play, and observing and surveying their experience playing the game. Their success will be measured by the ease of game play, accessibility, discoverability, and by their subjective ratings of the game given in a post-test survey. We will demo in class by allowing students in the class to play the game in real time. In addition, in order to show a game to completion during the demo, we can alter the game states and game rules to decrease the average game play time.

## MVP functionality
Players can visit the game’s url, join a game, and play it to completion.  Extensions (account statistics, AI, etc) will not be present and UI/art will not be fully fleshed out.

## Project roadmap
This project was chosen by our team because of the ability to compartmentalize and separate different features and stages of the project from one another. We feel that this is a great project for this class structure, because the MVP is challenging enough to require new skills learned by members of the group, while the game can still function with a limited interface.  Similarly, we feel that this project will not be too easy, as there can always be more work to be done, more features to be added, more detail added to the graphics, and more complexity added to the game cards.  The possibility of AI-controlled CPU players for incomplete groups to play against presents an exciting extension and challenge which would easily take up any extra time we have left at the end of the project.

## Stack
The nature of a board game like *Shadow Hunters* lends itself to an object-oriented approach. We plan to use Python for the game logic. The Python game logic will expose an API to the front-end of the game. We’re not too familiar with front-end development, but we anticipate setting up a JavaScript client/server architecture, then using WebSockets (possibly the sockets.io wrapper) to handle networking. Tentatively, the game will be deployed on an AWS EC2 instance and we will use Nginx for our web server and load balancer. Version control will occur in GitHub; for continuous integration we will use Travis CI’s online service linked to each push to GitHub.

## Team
### Gia Reyes (PC '20)

  <dl>
  <dt>Languages</dt><dd>R (familiar), C (familiar), Javascript (familiar), Python (familiar), Racket (familiar), Java (familiar), HTML/CSS</dd>
  <dt>Project background</dt><dd>Have not worked on any major coding group projects!</dd>

### Max Levatich (PC '20)

  <dl>
  <dt>Languages</dt><dd>C (expert), Python (familiar), Java (familiar), JavaScript (familiar), Bash (familiar), Perl (familiar), SQL (familiar)</dd>
  <dt>Project background</dt><dd>2D fighting video game in C/SDL, Large SaaS data engineering project</dd>
  </dl>

### Amrit Rau (PC '20)

  <dl>
  <dt>Languages</dt><dd>R (expert), Python (familiar), C (familiar), SQL (familiar), Bash (familiar)</dd>
  <dt>Project background</dt><dd>Large data engineering web app with Max and Vishal (Python/Flask, Bash, SQL); personal data science workflow tools (Python modules, R libraries); quantitative trading framework (Python/Flask, Pandas)</dd>

### Vishal Patel (PM '20)

  <dl>
  <dt>Languages</dt><dd>Python (familiar), R (familiar), MATLAB (familiar), C (poor), C++ (poor), Bash (poor), HTML/CSS (poor)</dd>
  <dt>Project background</dt><dd>Data engineering infrastructure as a service project, personal computer optimization scripts and packages</dd>
  </dl>

### Joanna Wu (BR '20)

  <dl>
  <dt>Languages</dt><dd>C (familiar), Java (familiar), Python (familiar), Racket (familiar), SQL (familiar)</dd>
  <dt>Project background</dt><dd>Have not worked on any major coding group projects!</dd>