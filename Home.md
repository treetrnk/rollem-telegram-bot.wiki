# Rollem Wiki Home

Welcome to the rollem-telegram-bot wiki! This bot allows you to roll all kinds of dice in your Telegram messages. 

## Commands

### `/roll` and `/r` 
Both of these commands do the same thing: they roll dice. After the command, use [dice notation](https://en.wikipedia.org/wiki/Dice_notation) (no spaces in the equation) to roll dice, and modifiers, or just do basic math. You can also add a comment after the equation by separating it with a space.

For example: `/r 4d10+3d6 Here's my comment!` (this would roll four ten-sided dice and add the result to the result of rolling three six-sided dice)

### `/rf` (Fate/Fudge Dice)
The `/rf` command is shorthand for Fate or Fudge dice, which have a plus side (+1), a blank side (0), and a minus sign (-1). By just entering `/rf`, the bot will convert that into `/roll 4df`, which is dice notation for four fate dice. You can also add a modifier to add to the result like this: `/rf 3` (which would roll `4df+3`)


## Fate Dice
To roll Fate or Fudge dice, you can use the 4dF notation, or the shorthand command /rf. Adding a number after the /rf will add it to the total of the four Fate dice. So /rf 3 will roll 4 Fate dice and add 3 to the result.

## Comments
You can add comments to the end of a roll by separating it from the equation with a space, like this: /r 8d6 Fireball!!!

## Highest/Lowest \*\*NEW\*\*
You can take only the highest or lowest result from a set of dice by adding an H or L to the dice notation (lowercase works too). This is for rules like D&D 5e's advantage and disadvantage.

For example: `/r 2d20h+3 Int + Advantage`

## Exploding Dice
Exploding dice are dice that can roll again and add to the total when the highest number on the die is rolled. These are used in games like Savage Worlds. To roll exploding dice, add an exclamation point at the end of the dice notation.

For example: `/r d20!+2`

## Support
This bot was created and is worked on in my free time and it is hosted on a server that I pay for with my own money. If you would like to say thanks, support further development, or check out some of my other projects, take a look at the links below.

 - [Sprig: A fantasy web story with RPG elements](https://houstonhare.com/stories/sprig)
 - [My RPG blog](https://rpg.nathanhare.net/)
 - [DriveThruRPG](https://www.drivethrurpg.com/browse/pub/10796/Nathan-Hare)
 - [Paypal](https://paypal.me/treetrnk)

 Code
 - [Github](https://github.com/treetrnk/rollem-telegram-bot)
 - [Report Bugs Here](https://github.com/treetrnk/rollem-telegram-bot/issues/new)