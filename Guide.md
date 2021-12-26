## About VO 
Virtual Olympiad (VO) is a platform for hosting multiplayer practice math contests in a competitive style using questions from past contests!

[**→ Check out the Virtual Olympiad website**](https://virtual-olympiad.herokuapp.com)

## Creating/Joining a Room
![image](https://user-images.githubusercontent.com/51487023/147419543-64594a14-4946-4f03-b9ae-e0b4f179c1cf.png)

Enter a name in the designated input box. You can then create/join rooms using the panels below. <br/>
To create a room, select a mode and you will be taken to the room lobby to configure settings. <br/>
To join a room, you will need the room code which is available to the owner of the room. <br/>

### Game Modes
Currently only *Normal* mode is available but more modes like *Team vs Team* or *Relay* are planned to arrive in the future.

## Configuring the Exam
![image](https://user-images.githubusercontent.com/51487023/147419807-7886d3d2-3d4b-4ca3-9cc0-75e985fd2ab0.png)

You are able to choose the time limit, question amount, question sources, and additional settings for the game. You can select *Allow Players to Modify Settings* as the Room Owner to allow other players to choose as well (could get chaotic), but they are still not able to configure admin settings like *Allow Players to Modify Settings* or starting the game.

- Question Amount: 1-50 questions
- Time Limit: 5-180 minutes
- Question Sources: AMC 8, AMC 10, AMC 12, AIME (more to come!)

Once you have finished configuring game details, click *Start*.
Once you have finished configuring game details, click Start to start the game. 
Click *Leave* at any time to leave the room. If the room owner leaves, ownership of the room will be passed to the second player.

### Problem Generation
It will take around 3-5 seconds for the server to generate your questions.

VO generates roughly equal amount of questions from each source selected. For example, if you chose AMC 8, AMC 10, and AIME with 14 questions total, it will generate ~4 questions from each source with some sources having a bit more.

### Problem Sorting
> Only applies if you enable *Sort problems by difficulty*

The problems are sorted by a difficulty algorithm that takes into account the test (AIME > AMC 10), question number (Q13 > Q2), and year (2020 > 2002). This difficulty algorithm follows the estimated difficulty provided by AoPS, just linearly interpolated and with consideration to the year of the problem. It's obviously unable to be perfect but it's good enough.

## During the Exam
During a game, you will see the *Timer* on the top left, the *Submit* button on the top right, the *Player Status Bar* between them.

The questions will be shown below. For multiple choice questions, simply input the character of the answer (case does not matter).

![image](https://user-images.githubusercontent.com/51487023/147419841-e0f5d431-9eee-4cb4-b2f1-2bd08ff7495a.png)


For integer answer (such as AIME) questions, input the integer answer (leading zeroes don't matter).

![image](https://user-images.githubusercontent.com/51487023/147419919-c0c08f18-8e50-4511-a85a-f5a581d32aeb.png)

### Submitting
To submit your answers, simply click the *Submit* button. Once the timer hits 0, your answers will be automatically submitted.

![image](https://user-images.githubusercontent.com/51487023/147419995-30a4790b-06fa-4c69-b828-ba54ed4f2979.png)

Once you submit your answers, the status bar will display your *Time Used* and *Score*. Your status will also change to *Submitted*.

The correct answer will be displayed on the bottom right of each problem. On the top right will be a info circle which when hovered over will display the problem source. You can click the info circle to get linked (on a new page) to the AoPS page of the problem.

![image](https://user-images.githubusercontent.com/51487023/147421879-da4a368b-2063-44e8-9c2e-442a711d8535.png)

## After the Exam
Once the timer is up or everyone has submitted, the game will be finished. 

You will be able to see the rankings of the players, sorted by *Score*, and then by *Time Used*. There are no penalties for wrong answers (more configuration for this to come).

![image](https://user-images.githubusercontent.com/51487023/147420086-614e7120-be82-4c98-a9b1-dec4996c9dca.png)

Below that you will still have access to the problems and solutions.