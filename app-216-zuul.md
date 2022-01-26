# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
 

Game: findjohn

In the game the objective is to walk around the university and the carpark and the more you walk around your health goes down by every step you take. The aim of the game is to get to 0 and this is when the game will end however there is lots of rooms but can only get into them with certain words in different rooms for example if you’re at the reception you can only go to the gym from the reception by going south. There are items which can be found to help you lower your health down but are very hard to find. GOOD LUCK!!!

   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (drink, vape, keys and book)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
6. allowing for the user to quit the game when typing quit.
## Example findjohn Rooms
![findJohn Starting Rooms](https://github.com/BNU-CO452/bluej-apps21-Haider540/blob/master/app216-zuul/map1.JPG)
## Example of Game Requirements
our game will consist of 9 rooms based on findJohn. this is a game where you have to find the player and the items in the room which will give you extra points to make you win the game. the items will be in different rooms and must find the items in order to progress.
### Item List
1. vape
2. drink
3. keys
4. book

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-Haider540/blob/master/app216-zuul/class.png)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/BNU-CO452/bluej-apps21-Haider540/blob/master/app216-zuul/ljljnnionjk.JPG)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | reception to gym  | "Go north" | at gym | in the gym  |none |    
| 02 | reception to theatre | "Go east"  | at theatre | at the theatre |none  |    
| 03 | reception to car park | "Go south"  | at car park |at the car park  |none  | 
| 04 | reception to toilet  | "Go west"  | in the toilet |at the toilet  |none  |
| 05 | kitchen to elevator | "Go left"  | in the elevator |inside the elevator  |none |
| 06 | kitchen to gym  | "Go right"  | in the gym |at the gym  |none  |
| 07 | quit  | "quit"  | quits the game | the game quits when typed in |none  |
| 08 | fire exit to gym  | "Go inside"  | in the gym | at the gym | none |
| 09 | elevator to reception  | "Go west"  | at the reception |at the reception  |none  |
| 10 | prayer room to theatre  | "Go north"  | at the theatre |at the theatre  |none  |
| 11 | prayer room to reception  | "Go east"  | at the reception |at the reception  |none  |
| 12 | front desk to gym  | "Go left"  | at the gym |at the gym  |none  |
| 13 | front desk to theatre  | "Go right"  | in the theatre |in the theatre  |none  |
| 14 | toilet to kitchen  | "Go east"  | in the kitchen | in the kitchen |none  |
| 15 | theatre to reception  | "Go west"  | at the reception |at the reception  |none  |
| 16 | gym to fire exit  | "Go fire exit"  | at the fire exit |at the fire exit  |none  |
| 17 | gym to car park  | "Go south"  | in the car park | in the car park |none  |
| 18 | front desk to car park  | "Go left"  | in the car park | in the car park  |none  |
| 19 | front desk to theatre  | "Go right"  | at the theatre |at the theatre  |none  |
| 20 | pick up item  | "pick up"  | picks up vape |cannot find item  |the item cannot be found when the user enters the room. |
   
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/bluej-apps21-Haider540/blob/master/app216-zuul/number1.JPG)
![Example Game](https://github.com/BNU-CO452/bluej-apps21-Haider540/blob/master/app216-zuul/number2.JPG)
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*
1) allow the player to pick up the items.
2) make the elevator go to other places instead of one.
3) add another player to the game.
4) add comments to the code so it is more simple.
5) give ways in the game to make the health go lower quicker.

