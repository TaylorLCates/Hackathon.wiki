# Welcome to the Improving Hackathon wiki!

## Problem Statement
The goal of the improving Hackathon is to create a game that is fun and interesting to play.

## General Approach
Team TREE (Taylor, Rachel, Ethan, and Eddie) have worked to create a game that will take walk the player through 6 grueling and fun filled levels.  Through the first five levels, the player will be met with an adversary that can be defeated by playing a mini-game.  If the player wins, he/she is awarded a prize to be utilized later in the game.  To beat the final adversary, the player must properly utilize all of the items previously awarded.  Upon successfully winning the game, the player will go on to receive several multi-million dollar endorsement deals from various gaming, tech, and energy drink companies, and also receive a rabbit's foot key chain.

### Game Constructs
The following table outlines the high level game constructs for the game.

| Order | Location                          | Adversary                | Item Dropped             | Mini-Game                                                                         | Game Mechanics                                                                                                                                                                                               |
|-------|-----------------------------------|--------------------------|--------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1     | Comic Con                         | Fan Girl                 | Hello Kitty Backpack     | [Answer Questions](https://github.com/TaylorLCates/Hackathon/wiki/Fan-Girl-Trivia-Questions) - what's my favorite fandom?                                      | Need to make a Hashmap of Questions and answers                                                                                                                                                              |
| 2     | Game Stop                         | Not Tim                  | D20                      | Roll a D20 higher number than tim                                                 | Need to make a simple random number generator (one variable for Not Time, one for player)                                                                                                                    |
| 3     | Mom's Basement                    | Bearded Basement Dweller | Mountain Dew             | Help him find a cheat code                                                        | Give range of 20 number window of numbers 1-100. Generate a prime in that range for the player to try to guess.                                                                                              |
| 4     | To Scale Millenium Falcon Replica | Han Incredibly Solo      | Hokey Religion           | Mad Lib starwars quotes                                                           | Regular mad libs - you fill it out, you win                                                                                                                                                                  |
| 5     | Generic City Park                 | LARPer                   | Authentic Replica Armour | Attack until the LARPer yeilds                                                    | Regular attack/swing mechanics. Include fun Monty Python quotes: none shall pass                                                                                                                             |
| 6     | Final Destination                 | The Master Hand          | Thumbs Up                | Use all the things we have collected to defeat him (figure out the correct order) | Random permutations of the 5 previous items.  You have to hand them to master hand in the correct order, one at a time.  If it isn't the correct one, it will throw all the items handed so far back at you. |

## # Shuffle Collection:
        if (1==1){
            ArrayList<String> nfcEast = new ArrayList<String>();
            nfcEast.add("cowboys");
            nfcEast.add("redskins");
            nfcEast.add("giants");
            nfcEast.add("eagles");
            Collections.shuffle(nfcEast);
            System.out.print(nfcEast.get(0));
            return;
        }