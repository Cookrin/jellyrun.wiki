#1.  This week's plan
## Accomplish the Single Play Mode

###Description

Make the Gameover Scene and trigger it. Create the fishes' several attack patterns and adjust the game balance by user testing. Polish the design of basic objects.

### (Milestone for the week)

・Make the Gameover Scene(show scores and times of death)

・make the trigger of Gameover scene

・・When Jellyfish got hit

・・When Jellyfish falls behind and gets close to the left wall

・Add Jellyfish's rotation action

・Add fishes' horizontal and follow attack patterns

・Make the multi-layer background(the map) auto move ahead and repeat the map

---End of MVP

・Design and create the backgrounds, Jellyfish(the player) and fishes(the enemy) **after MVP**

・Add Jellyfish and fishes moving animations **after MVP**

・Add water reflection when touching the screen **after MVP**

#2.  Daily Review

##2.1  Mon - Action

###Liked -

Just watch and do not interrupt test users' actions!

###Learned -

・Refined the fishes' vertical attack patterns and compacted the code

・Created a smartFish(who tracks jellyfish)

・Learned how to use the rotation action and the follow action

・Learned the basic concepts of play testing

###Lacked -

・Set the timing of the smartFish's appearance

###Longed for -

・Add the animation: the fishes will wave their tails when swimming

##2.2 Tue - Action

###Liked -

・The game Blek impressed me by using the power of gravity to create a unique experience.

###Learned -

・Implement the horizontal attack patterns and adjust with vertical attacks

・Added Jellyfish's rotation action when jellyfish moves

・Learned how to use cocos2d::vector, ref(retain and release), and value

・Set the camera to follow the jellyfish

###Lacked -

・Make the Jellyfish rotate more naturally

###Longed for -

・Add another fishes' attack pattern by using BezierTo

##2.3 Wed - Rotation & Collision

###Liked -

・The light effect in the game God of Light

###Learned -

・Set the fishes' rotation of four directions

・Made the player got killed when got hit by the enemy and trigger gameover

・Learned from the Imposter Syndrome to not be overconfident or lack of confident, and the importance of getting feedback from others

###Lacked -

・Fix the bug of the fishes' rotation of four directions

・Fix the bug of fish and Jelly's collision

###Longed for -

・Create Jellyfish animation when it appears on the screen

##2.4 Thu - Parallax Node

###Liked -

・SHIP YOUR PRODUCT FAST!

###Learned -

・Created the multi-layer background

・make the parallaxNode move right repeatedly and its children move in several speeds

###Lacked -
・Fix the bug: there is a black line when go forward

###Longed for -

・Create a huge underwater scene and the camera will follow the Jellyfish **after the MVP** 

・Let the fishes stop on the screen before they move to give users a hint about fishes' movement, by Ken's advice

##2.5 Fri - GameOverScene

###Liked -

###Learned -

・Create a gameover scene, in which the background is the snapshot of the GameScene

・In the gameover scene, create a Continue by watching the game video Advertising button to continue playing the game

・・Player can "CONTINUE" playing once by watching the the game video Advertising 

・・Icon References: 

[https://www.iconfinder.com/icons/453376/control_movie_multimedia_play_player_start_video_icon#size=128](https://www.iconfinder.com/icons/453376/control_movie_multimedia_play_player_start_video_icon#size=128)

[https://www.iconfinder.com/icons/357575/control_crisp_media_movie_multimedia_on_outline_play_play_button_player_push_shape_video_watch_icon](https://www.iconfinder.com/icons/357575/control_crisp_media_movie_multimedia_on_outline_play_play_button_player_push_shape_video_watch_icon)

・In the gameover scene, create a "PLAY AGAIN" button to start a new Single Play game
・・PlayAgain Button Reference: [http://simpleicon.com/return_arrow.html](http://simpleicon.com/return_arrow.html)

・In the gameover scene, create a "NEW MULTIPLAY" button to start a new Multiplay game

・・Icon Reference: 

[http://iphone.appstorm.net/reviews/games-reviews/olo-multiplayer-done-right/](http://iphone.appstorm.net/reviews/games-reviews/olo-multiplayer-done-right/)

・Update the player's highest score (based on distance of Jelly moved) and the accumulative times of Death

・Create the gameover scene and show Scores and times of Death on it

・Draw a white line under the highScoreLabel and totalDeathLabel to divide the label and the updated numbers

###Lacked -

###Longed for -

・Feedback of the Play testing

・・Let the fishes stay on the screen for one second, and then they move fast (Ben, Ken)

・・Make a control panel when you tab the screen (Shota) 

・・In tutorial, tell the user how to move by using transparent arrow and show Jellyfish's moving path when they give an action

・In tutorial, teach users about every fish attack pattern separately

・Create a smaller button to enter the leader board, which will show the ranking of users by their highest score

・・Icon Reference: [https://www.iconfinder.com/icons/334326/achievement_announcement_cup_leaderboard_prize_trophy_win_winner_icon](https://www.iconfinder.com/icons/334326/achievement_announcement_cup_leaderboard_prize_trophy_win_winner_icon)

・Create a smaller button to contact ME via Facebook, twitter, etc

・・Author: http://www.christophervlombardi.com/

・・ContactMe Reference: [https://dribbble.com/dvclmn/projects/247494--Untitled-Photography](https://dribbble.com/dvclmn/projects/247494--Untitled-Photography)

・When Jellyfish runs over a certain distance, give a reaction to praise the user

・Add some light effect

##2.5 Weekend - POLISH UI and FIX BUGS!

###Liked -

###Learned -

・Learn to use Bezier and create a Bezier attack pattern of fishes

・Fix the bug of rotation and position of blind fishes

###Lacked -

###Longed for -

・Color Design

・・Reference: material design and [http://iphone.appstorm.net/reviews/games-reviews/olo-multiplayer-done-right/](http://iphone.appstorm.net/reviews/games-reviews/olo-multiplayer-done-right/)

・Language resolution -- Watch how Ken realized it

#3.  Week Review

Did you accomplish your goals for the week?  Why or why not?


# References

The default and info icon image I may use later

http://synermous.com/