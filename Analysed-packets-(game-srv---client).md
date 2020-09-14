List of already analysed packets sent and received in the app game server<->client.

Packets sent when character logs in the game world:
| Packet Opcode | Packet Structure Name | Commentary |
| :-: | :-: | :-: |
| C3:F3:00 | PMSG_CHARACTER_LIST_SEND | |
| C1:DE | PMSG_CHARACTER_CREATION_ENABLE_SEND | allows client to create new characters. (?) |
| C1:26:FE/FF | PMSG_LIFE_SEND | character's life and shield. |
| C1:27:FE/FF | PMSG_MANA_SEND | character's mana and BP. |
| C1:0F | PMSG_WEATHER_SEND | |
| C1:03 | PMSG_MAIN_CHECK_RECV | ping packet to keep connection active. (?) |
| C3:F3:03 | PMSG_CHARACTER_INFO_SEND | base character info like strength, dexterity, etc. |
| C4:F3:10 | PMSG_ITEM_LIST_SEND/PMSG_ITEM_LIST | character items (equipped and inventory). |
| C1:F3:11 | PMSG_SKILL_LIST_SEND/PMSG_SKILL_LIST | character skills and its position in skill bar. |
| C1:A0 | PMSG_QUEST_INFO_SEND | character quests. |
| C2:12 | PMSG_VIEWPORT_SEND/PMSG_VIEWPORTCREATE_CHANGE | a player viewport info - used to inform the client where and how a player is. |
| C1:0D | PMSG_VIEWPORTCREATE_CHANGE | message text to be shown in the mid-bottom screen. |
| C1:F3:30 | PMSG_OPTION_DATA_SEND | character's saved hotkeys QWE, skill bar, etc. |
| C2:C0 | PMSG_FRIEND_LIST_COUNT/PMSG_FRIEND_LIST | player's frend list. |