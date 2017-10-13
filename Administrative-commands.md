After creating a *Code Hunting Game* ([see instructions](http://codehunting.games/create)), the Telegram bot will continue to see you as the games “administrator”.
That is, a set of administrative commands is available to you, that give you access to information about the status of the game.

The following commands are at disposal:

* `/help`: shows the list of commands available.
* `/overview`: displays a full list of all teams registered to the game and their state (i.e., that they are currently doing).
  ![Overview command](http://codehunting.games/assets/images/admin-commands-overview.png)
* `/leaderboard`: shows the list of teams playing, sorted by ranking. Can be used when the game is over to show the final arrival order.
* `/info X`, where `X` is a team ID as shown in the command above: displays additional information about a single team, including the current action and the solution to the currently assigned riddle, if any.
  ![Overview command](http://codehunting.games/assets/images/admin-commands-info.png)