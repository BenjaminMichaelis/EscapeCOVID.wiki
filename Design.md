[Here's the design diagram.](https://imgur.com/a/erlytqh)

Trying to embed a photo in here but it doesn't look like GitHub allow image embedding. Apparently only url embedding is available.


**Here are some parts that we may need in the code:**

-Declaration of variables

-window

-font/label (to display the score)

-circles: for the player and the virus(can fill with images)

-game loop:
       ideas on how to: movement of player may be similar to snake

                        random placement of the virus(similar to the fruit from snake)

                        like the pong ball bounces off the paddles the virus will need to do so off the walls

-input detection: key pressing for player

-render: must have to allow game to play

---
**Comment on the core design of the game:**

Not sure if we talked about this in our previous zoom meeting, but would it be a good idea to have a timer for each stage, during which we control the movements in the map and avoid getting hit by the viruses?

After each win we either increase the number of viruses on screen or the speed of the moving viruses or both.

After having passed a certain number of stages, player can start unlocking weapons and vehicles.
**Karl, 2020-06-11-1057**

