# Game Description

This is an extention of our game from first semester, "En Pisee's Excellent Adventure". The goal being that we turn it from a text based choose-your-own-adventure RPG to a visual game in the style of Pokemon opening cutscenes, Undertale combat and dialouge sections and Henry Stickmen style choose-your-own-adventure style gameplay. Making use of minimalist visuals and a GUI for users to select their choices, this should make the game more visually interactive for the player as opposed to the theatre of the mind game play from the initial text based game.

The visuals are going to be minimalist to mimic DnD games where the players have a Dungeon/ Game Master (DM/ GM) who describes the game to the play to make their choices. En Pisee acting as the DM. Whilst En Pisee narrates the game, they simply react to the play through posture and facial expressions. However, if the player gets the "WTF" ending, more visuals will occur. Namely, the use of the bomb will cause an explosion in the distance and lighting the scene. Then, when the player attacks En Pisee, they will be set alight. Hopefully giving the game shock value since this is the only time there are visuals besides just En Pisee in the game. Otherwise, the game is wholly narrated by En Pisee.

The players will see En Pisee on the screen, narrating the game. There will also be text boxes on the top of the screen for En Pisee's dialogue and descriptions, a UI for the player to click buttons to make their choices as well as displaying their choice of weapon and any items they pick up.

# Greenfoot

For simplicity's sake. We are porting over the code from our first game into Greenfoot and addapting it to function as visual game. It makes it easier than recoding the entire game into a new language and still gives us the capability to turn the game into graphics based game and not a text based game. We can use Greenfoot's capabilities to create scenes in the world and buttons, En Pisee and other elements as actors. 

## Basic Features

1. The player can interact with the game using buttons.
2. The proceeds through a story based game and can reach one of two endings.
3. Player can use a special item at a certain time to get a special interaction.
4. Selecting the wrong option will cause a gameover.
5. Player can restart the game if they get a game over.
6. Player can select their weapon which displays in the UI.
7. Player's item will display in the UI.
8. The game has music.

## Optional Features

If we have the time, we would like to implement these features:

1. The player's weapon choice will affect the ending
2. The dragon battle choices will be timed and if the player 


# Game Analysis & Design

## Game Use Case Diagram

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/616527d0-c8de-4ac0-a90a-399d5fd15a60)

Note: This game is intended to work as the player works through to the end of the game and then can restart if they want. Only some of the stages link to the gameover screen and when the player reaches the gameover screen, they restart back at the beginning.

## Game Class Diagram

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/c200fbf3-ff35-41d1-bb43-d19d799a700f)

Note: The reason we have said main - gameover is due to their being multiple stages. Since there are a large amount, we have used a dash to state there are a range of stages to save on space and make the diagram less cluttered.

## Game Testing

| Test Case ID | Description |           Input          |     Expected Output    |     Actual Output    | Pass/Fail |
|--------------|-------------|--------------------------|------------------------|----------------------|-----------|
|       1      | Functional  |  follow main game story  | game progesses normaly |game progesses normaly|    Pass   |
|       2      |    Error    |press everything on screen| game funtions normaly  |   funtions normaly   |    Pass   |
|       3      | Performance |  attempt to crash game   | game funtions normaly  |   funtions normaly   |    Pass   |



### Initial Game Test

This instance of the game was early development. This was just to test a super basic UI set up, En Pisee as an actor, super basic buttons, display player's weapon and item.

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/ca757832-0f32-4e8e-af37-1e0681d830f7)

This is the opening screen of the game. Depicting most of the area the player will be lead around in the game. Showing a minimalist, black and white design. As this was an early test, the start button is simply a picture called "Option 1" which I used as a place holder for the time being.

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/be1db230-ad29-45a3-a84f-a5fca0715df3)

This is the introduction of the game. Simply showing En Pisee and a very rough draught of the UI. En Pisee stands in the middle, an the options the player gets to select are on the bottom of the screen.

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/9702ca0f-ada3-4611-8ea1-625bacbcb24d)

Here, the player has now obtained an item which displays at the bottom of the screen. The options also can change depending on the senario if the players have fewer than four options to select.

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/ba2e36f1-13c5-486c-86e3-0420608c7261)

Here, both the player's item and weapon displays next to the player options. You can also see, throughout these images, En Pisee's pose changes. Seemingly reacting to the player and the situation.

### Sound

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/99877fa3-288b-404c-8363-fe9015309435)

Here, I added music which plays when the player starts the intro screen. Which plays throughout the game. However, the issue is that when the player gets a gameover and goes back to this page, the music plays again and you have two instances of the music playing. 

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/d7949670-b0c1-454c-90dc-8b668051b824)

After hopping on a call, we were able to find a method to play the music throughout the game without looping errors. If the music isn't playing, this starts the loop.

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/61e882a1-144e-4b7e-8e8f-02120d913928)

Here, I added a noise so when a player presses a button, it makes a sound. I tried to impliment this in the actor itself but it didn't seem to work. So I copied the sound code across each button in the game. Whilst being a lot of added code which could be simplified, this was the simpliest solution for the time I had left.

# Example Finished Game

## Screen Shots

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/f5bb8c94-b0a6-4482-b065-c7c0749aa41d)

This is the opening page of the game with updated start button. Additionally, the button now makes a sound when clicked (as do all buttons in game).

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/fefb3e97-1d45-43e6-8e0f-ab975e5b8434)

This is the introduction page to the game. All of the buttons are now in consistent positions and the UI has been updated so everything is seperated. Making it easier for players to focus on certain sections. Additionally, music begins to play on this screen now.

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/67f442fa-d563-47c8-8397-d1d2055048ee)

Here, the player has now aquired their weapon and item which is now displayed on the bottom menu.

![image](https://github.com/Anabanana916/CO453App5.2/assets/114746439/4e991875-a05b-46c7-8863-cfb810318339)

This is the updated gameover screen. Simply a message and a menu button.


# Evaluation

The student should add five limitations or useful extensions that could be added to the application

Due to time restraints, we were unable to get the full features we wanted from the intial game translated across to Greenfoot. We wanted to have all of the endings in the game but were unable to get this feature to work how we wanted. If we had more time, we would have looked to have adjusted the method we had to link to senarios to either allow the weapon choice to have the original impact on the game. The weapons could have had an assigned value which could be carried across the game until the dragon encounter which would impact the options available to the player. Allowing the player to go down the route they want to get the ending they want.

The visuals are limited due to not being able to get certain endings. The WTF ending and the bomb interaction were meant to have special interactions where the visuals have more detail. Namely being the explosion from the bomb and a unique gameover screen whilst the WTF ending build up has the bomb going off, the town being on fire and the player killing En Pisee and having a large impact on the player due to the minimalistic style for the rest of the game. Since we had issues resolving the multiple endings, the visuals remain fairly limited. However, the do fill their role of looking like a typical pixely RPG game like Undertale and the cut scenes from early pokemon games. So the visuals work, but are limited in what they were meant to achieve.

Something fun that could have been added is a fail/ death counter. Instead of the game be "reach the end", it could show the player what paths they have taken, which endings they have achieved and how many times they have died attempting to get to said endings. Using a for each loop or if statements, we could note when a player dies or reaches a certain milestone. Which then adds to a counter which displays either stages the player reached, endings achieved and a score of their deaths. This also makes the game more player friendly and hints at the possability of multiple endings instead of making the player have to guess and find out.

A good imrovment would be to get the game to have more of its original features such as having the different weapons determine what kind of ending you have, or if you wait by the cliff for long enogh Enpisee just takes you up.

A limitation of the game is that when you fail you have to go all the way back to the begining.

