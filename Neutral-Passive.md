## Amnesiac

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118956193923207218/Amnesiac.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Impostor<br>
__Ability__: Report a Body and Join Their Team<br>
__Win Condition__: Wins With The Team They Joined Or Crewmates (if chosen)<br>

`Originally Developed by Discussions`<br>
`Idea by Town of Us Reactivated`<br>

Role Description

The Amnesiac reports a body to join the player's team.<br>

If `Steals Exact Role` is OFF then the Amnesiac becomes:

 Neutral Killer = Hitman<br>
 Neutral Passive = Opportunist<br>
 Crewmate = Sheriff<br>
 Else (e.g. Impostor Madmate, etc.) = Jester<br>

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Amalgamation

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118956193654775899/Amalgamation.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Impostor<br>
__Ability__: Report a Body and Gain Their Abilities<br>
__Win Condition__: Determined In Settings<br>

`Idea by Town of Us Reactivated`<br>

Role Description 

The Amalgamation gains (becomes) the abilities of every player they report.<br>

Game Options
|            Name              |                                  Description                              |     Type     |   Default   | 
| ---------------------------- | ------------------------------------------------------------------------- | :----------: | :---------: |
| Amnesiac                     | The probability of the Amnesiac appearing                                 |  Percentage  |     0%      |
| Maximum                      | How many Amnesiacs should spawn                                           |    Number    |      1      |
| Steals Exact Role            | Whether the Amnesiac commandeers the exact role of the player they report |    Toggle    |     OFF     |
| Has Arrows to Bodies         | Whether the Amnesiac has arrows to reportable bodies                      |    Toggle    |     ON      |
| Amalgamation                 | The probability of Amalgamation appearing                                 |  Percentage  |     0%      |
| ┣ Has Arrows to Bodies       | Whether the Amalgamation has arrows to reportable bodies                  |    Toggle    |     OFF     |
| ┣ Win Condition Determiner   | What role determines the Amalgamation's win condition                     |    Toggle    | Oldest Role |
| ┣ Max Absorbed Roles         | The max number of roles the Amalgamation can gain                         |    Number    |      ∞      |
| ┗ Absorb Modifiers           | If the Amalgamation also gains the modifiers (Oblivious is banned)        |    Toggle    |     OFF     |    

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Copycat

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1110842666305990666/image.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate <br>
__Ability__: Copies Killer's Role When Killed<br>
__Win Condition__: Win's With Killer's Team<br>

`Original Role & Idea by Tealeaf/단풍잎`<br>

Role Description
As Copycat, the first time you get attacked you'll change faction & role. If you were attacked by an impostor, you're now an impostor. If by a solo killer, then you're also a solo killer.<br>
Depending on the host's options, you may gain their 'progress' as well.

Game Options
|                Name                 |                              Description                          |     Type     |  Default  | 
| ----------------------------------- | ----------------------------------------------------------------- | :----------: | :-------: |
| Copycat                             | The probability of the Copycat appearing                          |  Percentage  |    0%     |
| Maximum                             | How many Copycats should spawn                                    |    Number    |     1     |
| Copy Role's Progress                | Whether Copycat copies players progress (e.g. tasks completed)    |    Toggle    |    OFF    |
| Shapeshift Into Attacker            | Whether Copycat shapeshifts into their attacker                   |    Toggle    |    OFF    |
| Killer Knows Copycat                | Whether killer knows they've tried to kill the copycat            |    Toggle    |    ON     |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Executioner

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118401712034684938/image.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate <br>
__Ability__: None <br>
__Win Condition__: Get Target Voted Off To Win<br>

`Originally Developed by Discussions`<br>
`Idea by Town of Us Reactivated`<br>

Role Description
Executioner’s Target is marked with a black name & win if their target is voted out. If the target dies before being voted out, the Executioner changes their Role and becomes Crewmate, Jester, or Opportunist according to a game option. If the target is the Jester, the Executioner can be an additional winner.

Game Options
|            Name              |                             Description                            |     Type     |  Default  | 
| ---------------------------- | ------------------------------------------------------------------ | :----------: | :-------: |
| Executioner                  | The probability of the Executioner appearing                       |  Percentage  |    0%     |
| Maximum                      | How many Executioners should spawn                                 |    Number    |     1     |
| Can Target Impostors         | Whether the Executioner can have an Impostor as a target or not    |    ON/OFF    |    OFF    |
| Can Target Neutrals          | Whether the Executioner can have a Neutral role as a target or not |    ON/OFF    |    OFF    |
| Role Change When Target Dies | The role given to the Executioner when their target dies.          | Role Options |   Jester  |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Hacker

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118401854703939604/image.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate<br>
__Ability__: None <br>
__Win Condition__: Fix Sabotages to Win<br>

`Originally Developed by Discussions`<br>
`Idea by The Other Roles`<br>

Role Description
As a Hacker, your goal is earn a number of points by fixing sabotages. You have the powers of a Repairman. Each sabotage fixed earns you one point.<br>

Game Options (incomplete)
|            Name              |                          Description                       |     Type     |  Default  | 
| ---------------------------- | ---------------------------------------------------------- | :----------: | :-------: |
| Hacker                       | The probability of the Hacker appearing                    |  Percentage  |    0%     |
| Maximum                      | How many Hackers should spawn                              |    Number    |     1     |
| Hacker Can Vent              | Whether Hacker can vent                                    |    Toggle    |    ON     |
| ┣ Vent Cooldown              | The cooldown of the Hackers Vent button                    |    Toggle    |    ON     |           
| ┗ Vent Duration              | The duration a Hacker can stay in the vent for             |    Toggle    |    ON     |
| Points Needed to Win         | The amount of points needed for solo win                   |    Toggle    |    ON     |      
| Fast Fixes Lights            | Whether Hacker can Fast fix lights                         |    Toggle    |    ON     |      
| Fast Fixes Reactor           | Whether Hacker can Fast fix Reactor                        |    Toggle    |    ON     |
| Fast Fixes Oxygen            | Whether Hacker can Fast fix Oxygen                         |    Toggle    |    ON     |
| Fast Fixes Comms             | Whether Hacker can Fast fix Comms                          |    Toggle    |    ON     |
| Fast Fixes Doors             | Whether Hacker can Fast fix Doors                          |    Toggle    |    ON     |
| Fast Fixes Crash Course      | Whether Hacker can Fast fix Crash Course                   |    Toggle    |    ON     |
| Fixing Doors Gives Points    | Whether fixing doors gives points                          |    Toggle    |   OFF     |

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Jester

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1110075885257769061/Donkjest.jpg?width=1074&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate/Engineer<br>
__Ability__: Options For Impostor Abilities (Venting & Impostor Vision)<br>
__Win Condition__: Get Voted Off<br>

`Originally Developed by Town of Host`
`Idea by libhalt`

Role Description
Jester gets a solo win if they can be voted out. Troll players in meetings, act sus in game.<br>

Game Options
|                  Name                  |                       Description                      |     Type     |  Default  | 
| -------------------------------------- | ------------------------------------------------------ | :----------: | :-------: |
| Jester                                 | The probability of the Jester appearing                |  Percentage  |    0%     |
| Maximum                                | How many Jesters should spawn                          |    Number    |     1     |
| Has Impostor Vision                    | Whether Jester has Impostor vision or not              |    Toggle    |    ON     |
| Can Use Vents                          | Whether Jester can use vents or not                    |    Toggle    |    ON     |
| Can't Call Emergency Meetings          | Whether Jester can call Emergency Meetings             |    Toggle    |    OFF    | 
| Minimum Meetings Before Ability To Win | How meetings must pass before Jester can win           |    Number    |     0     |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Opportunist

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118402280262225960/image.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate<br>
__Ability__: None<br>
__Win Condition__: Remain Alive Until Game End<br>

`Originally Developed by Town of Host`
`Idea by The Other Roles: GM Edition`

Role Description
Regardless of the game outcome, Opportunist wins if they survive to the end of the match.<br>

Game Options
|            Name              |                          Description                       |     Type     |  Default  | 
| ---------------------------- | ---------------------------------------------------------- | :----------: | :-------: |
| Opportunist                  | The probability of the Oppotunist appearing                |  Percentage  |    0%     |
| Maximum                      | How many Oppotunists should spawn                          |    Number    |     1     |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Phantom

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1109151817327190127/Screenshot_4508.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate<br>
__Ability__: Unkillable & Cannot Be Voted Out Until Last Few Tasks <br>
__Win Condition__: Complete Tasks To Win <br>

`Originally Developed by Discussions`<br>
`Idea by Town of Us Reactivated`<br>

Role Description
The Phantom cannot die until a set number of tasks (predetermined by host in settings) have been completed. When they are on their final tasks, everyone gets an arrow pointing straight toward them. Kill the Phantom before they finish tasks to stop them.<br>

Game Options (incomplete)
|               Name                |                                                 Description                                            |     Type     |  Default  | 
| --------------------------------- | ------------------------------------------------------------------------------------------------------ | :----------: | :-------: |
| Phantom                           | The probability of the Phantom appearing                                                               |  Percentage  |    0%     |
| Maximum                           | How many Phantoms should spawn                                                                         |    Number    |     1     |
| Immune to Range Interactions      | Whether the Phantom is immune to second-hand interactions from other roles (like a Firework)           |    Number    |     1     |
| Remaining Task Warning            | The amount of remaining tasks that will allow the Phantom to be targeted (i.e. killed/interacted with) |    Number    |     1     |
| Remaining Tasks for Targetability | The amount of remaining tasks that will trigger an alert to killers (arrow pointing to phantom)        |    Number    |     1     |
| Override Phantom's Tasks          | Options to customize Phantom's tasks                                                                   |    Toggle    |   OFF     |
| ┣ Allow Common Tasks              | Whether the Phantom will receive Common Tasks                                                          |    Toggle    |    ON     |
| ┣ Phantom Long Tasks              | How many Long Tasks will be assigned to the Phantom                                                    |    Number    |     5     |
| ┗ Phantom Short Tasks             | How many Short Tasks will be assigned to the Phantom                                                   |    Number    |     6     |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Postman 

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118402461347098624/image.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate <br>
__Ability__: Deliver Messages To Other Players <br>
__Win Condition__: Deliver All Messages & Avoid Getting Voted Out <br>

`Originally Developed by Discussions`<br>
`Idea by Town of Us Reactivated`<br>

Role Description (incomplete)
Complete tasks to receive Target information (arrows pointing to Target is an option for this role). Once Target is obtained (indicated by black name) Postman must deliver their message (touch the Target). Complete another task to get a new Target. Doing this before the last target's mail is delivered, results in suicide. The Postman will be revealed during the first meeting after they have completed deliveries to all living players. If the living players do not eject the Postman during this meeting, the Postman wins.<br>

Game Options (incomplete)
|            Name              |                          Description                       |     Type     |     Default     | 
| ---------------------------- | ---------------------------------------------------------- | :----------: | :-------------: |
| Postman                      | The probability of the Postman appearing                   |  Percentage  |        0%       |
| Maximum                      | How many Postmen should spawn                              |    Number    |        1        |
| Has Arrow To Targets         | Whether Postman receives an arrow to it's targets          |    Toggle    |        ON       |
| When Target Dies             | Options for what happens when the Postman's target dies    |    Toggle    | Deliver To Body |
| Override Postman's Tasks     | Options to customize Postman's tasks                       |    Toggle    |       OFF       |
| ┣ Allow Common Tasks         | Whether the Postman will receive Common Tasks              |    Toggle    |        ON       |
| ┣ Postman Long Tasks         | How many Long Tasks will be assigned to the Postman        |    Number    |        5        |
| ┗ Postman Short Tasks        | How many Short Tasks will be assigned to the Postman       |    Number    |        6        |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Schrödinger's Cat

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1034687568643641354/1118624014739456170/image.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate<br>
__Ability__: Changes Affiliation When Attacked<br>
__Win Condition__: Wins With Faction They Convert To<br>

`Originally Developed by Discussions`<br>
`Idea by The Other Roles: GM Edition`<br>

Role Description
The Schrödinger's Cat changes their affiliation with each attack against them! Win with the faction you convert into, but be careful! Cats only have so many lives!

Game Options
|                 Name                   |                                     Description                                 |     Type     | Default | 
| -------------------------------------- | ------------------------------------------------------------------------------- | :----------: | :-----: |
| Schrödinger's Cat                      | The probability of the Schrödinger's Cat appearing                              |  Percentage  |    0%   |
| Maximum                                | How many Schrödinger's Cats should spawn                                        |    Number    |    1    |
| Number of Lives                        | How many attacks the Schrödinger's Cat can receive before death                 |    Number    |    9    | 

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Survivor 

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118402611658371212/image.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate<br>
__Ability__: Can Protect Self From Attacks<br>
__Win Condition__: Survive Until The End To Win<br>

`Originally Developed by Discussions`<br>
`Idea by Town of Us Reactivated`<br>

Role Description
Survive to the end to win. Use your Pet button to protect yourself from attacks for short period of time. Cannot win with Executioner or Jester.

Game Options
|      Name      |                   Description                    |     Type     |  Default  | 
| -------------- | ------------------------------------------------ | :----------: | :-------: |
| Survivor       | The probability of the Survivor appearing        |  Percentage  |    0%     |
| Maximum        | How many Survivors should spawn                  |    Number    |     1     |
| Vest Duration  | The amount of time the Survivor is protected for |     Time     |   30s     |
| Vest Cooldown  | The cooldown for the Survivor's Vent button      |     Time     |   15s     |
| Vest Usages    | How many vests can be used by Survivor           |    Number    |    ∞      |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Terrorist 

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1118933321385250826/Screenshot_2023-06-15_064530.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Engineer<br>
__Ability__: None<br>
__Win Condition__: Finish All Tasks, Then Die<br>

`Originally Developed by 空き瓶/EmptyBottle`<br>
`Idea by Foolers Mod`<br>

Role Description
Finish all tasks and get killed to win. The Terrorist can also be voted out to win depending on host's settings.<br>

Game Options
|            Name              |                      Description                       |     Type     |  Default  | 
| ---------------------------- | ------------------------------------------------------ | :----------: | :-------: |
| Terrorist                    | The probability of the Terrorist appearing             |  Percentage  |    0%     |
| Maximum                      | How many Terrorists should spawn                       |    Number    |     1     |
| Can Win By Suicide           | Whether the Terrorist can win by suicide or not        |    Toggle    |    OFF    |
| Override Terrorist's Tasks   | Options to customize Terrorist's tasks                 |    Toggle    |    OFF    |
| ┣ Allow Common Tasks         | Whether the Terrorist will receive Common tasks        |    ON/OFF    |    ON     |
| ┣ Terrorist Long Tasks       | How many Long Tasks will be assigned to the Terrorist  |    Number    |     5     |
| ┗ Terroris Short Tasks       | How many Short Tasks will be assigned to the Terrorist |    Number    |     6     |
| Can Win By Exile             | Whether the Terrorist can win by Exile                 |    Toggle    |    ON     |

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Vulture

<img align="right" width="" height="200" src="https://media.discordapp.net/attachments/1108944832493277264/1111414343687475230/Screenshot_2.png?width=1193&height=671">

__Faction__: Neutral Passive<br>
__Base__: Crewmate<br>
__Ability__: Can Make Bodies Unreportable<br>
__Win Condition__: Eat Bodies To Win<br>

`Originally Developed by Discussions`<br>
`Idea by Goose Goose Duck`<br>

Role Description
Use the Report button to eat dead bodies and make them unreportable. The vulture can switch between eating bodies and reporting them using the Pet button. The Vulture wins when they've eaten a set amount of bodies, and they may also have an arrow pointing to dead bodies if enabled by host.<br>

Game Options
|               Name              |                          Description                       |     Type     |  Default  | 
| ------------------------------- | ---------------------------------------------------------- | :----------: | :-------: |
| Vulture                         | The probability of the Vulture appearing                   |  Percentage  |    0%     |
| Maximum                         | How many Vulture should spawn                              |    Number    |     1     |
| Required Bodies                 | Amount of bodies needed for solo win                       |    Number    |     3     |
| Has Impostor Vision             | Whether the Vulture has Impostor vision                    |    Toggle    |    ON     |
| Can Switch Between Eat & Report | Whether the Vulture has the ability to report dead bodies  |    Toggle    |    ON     |
| Can Use Vents                   | Whether the Vulture can use vents                          |    Toggle    |    ON     |
| Has Arrows to Bodies            | Whether the Vulture has arrows to dead bodies              |    Toggle    |    ON     |
  
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

