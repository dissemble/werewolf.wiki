Put on server

Dockerize

Game doesn't end if wolf dies and cultist is left

Body guard

It says night if someone votes when there’s no game running

Other Roles:  (Bodyguard, Captain, Detective, Drunk, Golem, Loudmouth, Martyr, Mentalist, Sasquatch, Town Crier, Tracker, Witness) per https://www.boardgamegeek.com/wiki/page/BGG_Werewolf_PBF_Role_List#toc14

Support multiple rooms (to support real use and testing)

Options framework to support changing time limits, available roles, etc

Improve wolf voting with dedicated wolf room (and maybe voting mechanic)

Template notifications:  notify("The wolf is $wolf_player. He looks scary").  Have the slack class pull out the player and slackify it, rather than needing a separate message type for each messaging templatization

lynch votes should show names with bots