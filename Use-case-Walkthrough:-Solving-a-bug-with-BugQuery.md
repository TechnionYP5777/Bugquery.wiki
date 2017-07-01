## BugQuery use-case project
For those who want to go through the bug-solving process in-person.

Download [this](https://github.com/TechnionYP5777/Bugquery/files/1116990/Yogi_Puzzle.zip) example and import it as a maven project. 
Now try and solve the bug yourself with the assistance of Bugquery. 

You can find some guidance in this walkthrough if it is required.

# Walkthrough

So.. You've got into a new project. You made a cool tile puzzle game.

<p align="center">
    <img src="http://i.imgur.com/1EDqC8l.jpg" align="center" width="250" alt="no tiles game">
</p>


It's working and is very cool, but you want to add an image to make it complete. 
So you find some tiles of the yogi bear photo and add them to your game.

<p align="center">
    <img src="http://i.imgur.com/x7zjrao.png" align="middle" width="500" alt="yogi tiles">
</p>

In order to add these photos to your project you add them to your resource folder and set it to be used as source.

<img src="http://i.imgur.com/OrG34LE.png" align="middle" width="100" alt="Set as source">

And add these images with GetResource():
<p align="center">
    <img src="http://i.imgur.com/yD3KcOc.png" align="middle" height="60" alt="getResource code">
</p>

We run the project, but... OH NO !!
You've got an exception ! 
<p align="center">
    <img src="http://i.imgur.com/cx1HGE1.png" align="middle" width="700" alt="stack-trace">
</p>

But don't worry ! BugQuery is on your side. Just click the BugQuery icon near the trace. <img src="http://i.imgur.com/eAEgT3s.png" align="middle" width="20" alt="stack-trace">

Now you are transferred to all the StackOverflow questions with similar traces.
You scroll down and find the assuring question title, "ImageIO wont import BufferedImage correctly". Very similar to our problem...

<p align="center">
    <img src="http://i.imgur.com/JXx3PFF.png" align="middle" width="700" alt="answer">
</p>

You read the answer and see that resources is actually at the base of the "bin" folder. You go check out the target folder in your project and see this is indeed the case.
The structure is as follows :
```
????target
?       mypuzzles
?            puzzle
?                Puzzle.class
?                TileHelper.class
?       1.png
?       2.png
?       ...
```
And understand the you need to reference back 2 folders (../../) in order to access the tile images.
So the correct code is :
<p align="center">
    <img src="http://i.imgur.com/ibgIL80.png" align="middle" height="60" alt="correct getResource code">
</p>

You can now re-run your code, and HURRAY ! It works ! 
<p align="center">
    <img src="http://i.imgur.com/P1qmz0b.jpg" align="center" width="250" alt="no tiles game">
</p>

Good job programmer ! and good job Bugquery !