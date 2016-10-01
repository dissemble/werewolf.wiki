Super rough design thinking:

# Game Timeline
- players join (add to players set)
- (game has default config, could be configured here)
- game is started (inProgress = true)
- roles are allocated to players
- game starts at dayNum 0, during the night
  - wolves get no action on N0
  - process seer: get view one randomly selected (other) player
- dawn
  - possible disallow some game actions (like voting) during this phase
  - do player messaging (game begun!  tell seer about view)

Loop through day/dusk/dawn/night:
- day
  - day is scheduled to end at some time x (can be sped up if ALL players lock actions)
  - day actions unlocked
  - voting
- dusk
  - possible disallow some game actions (like voting) during this phase
  - votes tallied, lynch happens (or not).  if no vote from a player, than no vote from a player  
  - do player messaging (foo killed, prompt wolf/seer for actions)
- night
  - night is scheduled to end at some time x+y (can be sped up if ALL players lock actions)
  - night actions processed IN DEFINED SEQUENCE (e.g. bodyguard, seer, wolf)
- dawn
  - possible disallow some game actions (like voting) during this phase
  - do player messaging (tell seer about view, reveal nightkill, whatever)


# classes/types
**type Role**
- name
- side

e.g
Role('villager', good)
Role('werewolf', evil
Role('seer', good)
Role('captain', good)
Role('bodyguard', good)

**type Player**
- str name (just slack username for now)
- Role role
- nextAction?

**type Game**
- set players
- bool inProgress
- list availableRoles
- dayNum
- time(day/dusk/night/dawn)

# Notes
- don't preclude appropriate abstractions for multi-protocol play with development of adapters (slack, irc, web, etc)
- dockerized
- super simple to use out of the box
- don't preclude plugging in AI players
- https://github.com/dblock/slack-ruby-bot