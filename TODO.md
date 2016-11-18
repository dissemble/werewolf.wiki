
1) Notify players who can act at night that it's time for them to do so via DM

2) Set round duration

3) Options framework.  `options` to see all options, current values, and defaults. `option optionname value` to set new value.  `option ALL default`.

4) show remaining to vote (in PR, birdonfire)

vote nightfall

claim should replace claims for dead players with their actual roles

'recap' command

win conditions need to be specified

reconfirm participation right as game starts, drop anyone who doesn't respond


Support multiple rooms (to support real use and testing)

Other Roles:  (Captain, Detective, Drunk, Golem, Loudmouth, Martyr, Mentalist, Sasquatch, Town Crier, Tracker, Witness) per https://www.boardgamegeek.com/wiki/page/BGG_Werewolf_PBF_Role_List#toc14

Dockerize

Improve wolf voting with dedicated wolf room (and maybe voting mechanic)

Template notifications:  notify("The wolf is $wolf_player. He looks scary").  Have the slack class pull out the player and slackify it, rather than needing a separate message type for each messaging templatization

Add support for slack buttons
