# CART 315 Exploration Prototype 2

## <b>Design Hypothesis</b>  

By presenting to the player a simple simulation with one solution to complete it, if I set a timer of 30 seconds, then will the player be able to complete the simulation without getting distracted?

## <b>List of questions for playtesters</b>
<ol><li>Since you did not have any instruction, what was the first thing you wanted to do?</li> 
    <li>Which potion was more appealing to you? *Why did you aim for the green/blue/red potion?</li> 
    <li>Did the timer stress you out?</li>
    <li>Were the controls too sensitive?</li></ol> 

*If the player did decide to aim for a specific potion
  
  ## <b>Playtesting Notes</b>  
  
  ### <b>Player 1</b>
  
  <ul><li>Skipped platform to platform instead of running through it → <em>this surprised me since I didn't think of that</li> 
    <li>Noticed that the first controller could super jump (different jump height)</li> 
    <li>Not sure if it's a win-or-lose type of game</li>
    <li>Questions about different timing (running speed)</li></ul>

  <b>Q&A</b>
  <ol><li>Finish the race!</li> 
    <li>Hmmm...I kind of skipped them to see if I can finish first...But the blue one looks appealing (pointing at super jump power-ups)</li> 
    <li>I didn't even notice the discrete timer in the corner</li> 
    <li>The speed is not too fast nor too slow, allowing adequate play to all players from rookies to experienced gamers</li></ol> 
 
  <b>Comments:</b> 
  <ul><em><li>I like the destructibility of the portal → the fact that I can knock it over to finish the game is hilarious</li> 
    <li>The water plane should have a different sense of depth so it won't look so flat</li> 
    <li>LOVE the lego flooring platform! Though the contrast between the water texture and the funky lego platform is a bit contrasting. Maybe try to have a more similar in terms of themed textures</li>
    <li>For better performance, I think it would be nice to create a sense of relief (using lego blocks) and levels (faster/slower speed, jump/not jump allowed)</li></em></ul>
  
  ### <b>Player 2: Max</b>
  
  <ul><li>Would make sense to pursue the potions and collect them all but jump away from the platform instead</li> 
    <li>Think that colours on the lego platform hint at colour association with the potions (red, yellow, orange, blue, green)</li> 
    <li>Potions are <b>speed</b> superpowers</li>
    <li>Didn't try to knock down the portal till accidentally bumped into it</li> 
    <li>Noticed a white arched line when jumping down the platform (noticed the sphere shape of the first controller)</li> 
    <li>Noticed the counter not working immediately from the start</li></ul>

  <b>Q&A</b>
  <ol><li>I went ahead and test the game over state haha but I would run and follow the given path before trying something else like jumping one platform to another</li> 
    <li>I really like the blue potion despite I think it would act as a slow-motion power-up to reduce speed gained from the green potion</li> 
    <li>I didn't even notice the timer but I did notice the counter not working</li>
    <li>The controls are good, though I imagine this game will have more levels so maybe make it slower for the first levels</li></ol> 

  <b>Comments:</b> 
  <ul><em><li>Haha Potion Counter under construction, that's an amusing way to show something doesn't work for now</li> 
    <li>I think it would be nice to create narrow paths to incite the players to walk slower at certain a point of the path, else they would fall (or they can try to jump?)</li> 
    <li>For a more interesting feature at the end when the player has completed the race, add some target or so and let them try to jump to land on one of the targets to earn extra points or some type of reward. It could just be a type of way to congratulate the player's success</li>
    <li>Very funny and intriguing that I can push the portal and make it fall</li></em></ul>
    
  ### <b>Player 3: Alex</b>
  
  <ul><li>Went straight for the potions</li>
    <li>Think the game is pretty straightforward and completed it in under 15 seconds</li> 
    <li>Potions are for speed and jumping</li> 
    <li>Appreciate the fun and enjoyable aspect of the game with a certain amount of freedom</li></ul>
    
  <b>Q&A</b>
  <ol><li>Collect the potions of course</li> 
    <li>Hmm the potions don't really speak to me since I find the design of the aspect a bit out of theme since there's the lego, potions and water but I understand that you were testing out things</li> 
    <li>I didn't know that it was a timed game since the timer is very discrete in the corner but I think it would make it a much more fun and challenging game, especially when it's about a running game</li>
    <li>Controls are nice and smooth but it would be better if they had more control on the speed (slower and slightly harder to move fast to make better use of the potions)</li> 
    <li></li> 
    <li></li></ol> 

  <b>Comments</b>
  <ul><em><li>This game has the potential for a really addicting racing or so game</li>
    <li>The lego platform is colorful and gives a nice sense of an enjoyable time</li>
    <li>You can make different scenes to make different levels</li>
    <li>You can make an invisible box to indicate that you finish the race</li>
    <li>Cool feature to push objects around</li></em></ul>
   
  ### <b>Player 4</b>
  
  <ul><li>went through the game like how I thought (walking/running from one platform to another without jumping/skipping)</li>
    <li>Clear game: I didn't need to scan my surrounding as I had full access to the scene (the platform's starting and ending points, the potions, the path to succeed the level)</li></ul>

  <b>Q&A</b>
  <ol><li>Collect potions to reach the endpoint</li>
    <li>The green potion appears as a health bar so it would give extra time. The blue potion speaks longevity so it would be for a longer length jump and the red potion screams energy so it would be a speedy recovery power-up</li>
    <li>Controls are very fluid, especially when it's for a running game with a time challenge</li></ol>

  <b>Comments</b>
  <ul><em><li>Now that you mentioned the timer, I can see it clearly as a game requiring one to run to get to the endpoint as fast as possible</li>
    <li>With a lot of potential, I think you should create new paths to incite players to strategize on how they can get to the endpoint (e.g: should I choose this shortest path without power-ups or the other long way with potions?)</li>
    <li>You can make different scenes to make different levels</li>
    <li>You can make an invisible box to indicate that you finish the race</li>
    <li>Cool feature to push objects around</li></em></ul>

  ### <b>Common Issues<b>

  <ul><li>Timer did not function (due to bugs)</li> 
    <li>Counter doesn't work</li> 
    <li>As long as the game objects I create have a collider, it will trigger a game over state over and over...</li></ul>

  ### <b>Suggestions or Improvements to make<b>
  
  <ul><li>Make challenging game levels</li> 
    <li>Add/Fix timer and counter</li> 
    <li>Add more relief and depth to the platforms</li>
    <li>Make the control less sensitive → move slower or restrict the movement or jumping options</li> 
    <li>Create other paths giving players options to make strategies to get past the level</li> 
    <li>Make paths come in different sizes</li></ul>

  ## <b>What did I learn?</b>
  
  I was surprised that the portal could be knocked down, that playtesters skip platform to platform rather than follow the built path and that the playtesters would try to jump as furthest as they can after arriving at the endpoint. There were many bugs, caused by one which made others malfunction with it. That said, I  will fix them and build a more challenging game with different levels of difficulty so that the player can strategize their way to the endpoint.

  Overall, I learned that the prototype has successfully distracted 75% of the playtesters, despite the potions not functioning properly (being pickup once going over it. I can conclude that with or without a timer players will get distracted and want to collect items before reaching the end of the game.

  