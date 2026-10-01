Here is a list of commands added by this plugin and how to use them.

## /menu
This command opens the main menu, which is where most of the player options will be accessible from.

## /home
> [!NOTE]
> The server owner can disable this command if they wish.

This command initiates a teleport sequence that warps the player to their spawn point after standing still for 5 seconds.  The teleport sequence will be cancelled if the player moves during the countdown.

## /withdraw
Options:
* /withdraw [amount]<br>
    This command will withdraw the given amount from the player's balance if it is available and give them a banknote.  This is useful for withdrawing banknotes of a custom size.

## /team
> [!NOTE]
> Only some of these options will be available depending on whether the player is on a team or not and whether the player is the leader of the team.

Options:
* /team create [team name] [team color]<br>
    This command will create a new team if the player is not already in one using the given name and color.  The creator of the team will be the leader.  <strong>Note that the server owner can disable creating new teams.</strong>
* /team accept<br>
    This command will accept the pending invite to join a team if the player is not already in one.
* /team decline<br>
    This command will decline the pending invite to join a team if the player is not already in one.
* /team list<br>
    This command lists all players currently in the team if the player is in one.
* /team pvp check<br>
    This command checks whether players in the team can hurt each other if the player is on a team.
* /team pvp set [can pvp]<br>
    This command sets whether players in the team can hurt each other if the player is on a team.  Only the team leader chan change this.
* /team invite [player]<br>
    This command invites another player who is not already in a team to join the team.  There are restrictions on how fast invites can be sent out.  Only the team leader can do this.
* /team kick [player]<br>
    This command removes the given player from the team if they are already in it.  Only the team leader can do this.
* /team leave<br>
    This command removes the player from their team if they are in one.  The team leader <strong>cannot</strong> do this.
* /team delete<br>
    This command deletes the team.  This can only be done if the team is empty except for the team leader.  Only the team leader can do this.

## /claim
Options:
* /claim add outpost [outpost name] [outpost color]<br>
    This command claims a new outpost in the chunk the player is in if they are currently able to.  The name cannot match with the name of an existing outpost.  <strong>Note that the server owner can disable new claims.</strong>
* /claim add chunk [outpost name]<br>
    This command claims a new chunk for the given outpost.  The new chunk must be adjacent to chunks this outpost already claims.  <strong>Note that the server owner can disable new claims.</strong>
* /claim list<br>
    This command lists all current outposts for the player.
* /claim remove [confirmation]<br>
    This command removes the claim on the chunk the player is in.
    * If the chunk is an outpost, [confirmation] must be the name of the outpost.  The outpost and all claims attached to it will be removed and refunded to the player.
    * If the chunk is a claim, [confirmation] must be "confirm".  The claim attached to this chunk will be removed and refunded to the player along with any chunks that may have been disconnected from the outpost.