# Teamspeak-GO Guide
Teamspeak-GO is a simple library is in the early stages of development. The library is intended to be used by GO applications that need to manage a Team Speak server through the query interface.

Because the Team Speak query uses Telnet data, server queries are transmitted using plain text and could be vulnerable to snoopers. For security reasons you use this library on the same server as your Team Speak server and keep traffic protected behind a firewall.

**Quick Reference Guides**
* A simple usage guide can be found in the project [read me](https://github.com/samuelgrant/Teamspeak-GO#simple-usage).
* [Return types](https://github.com/samuelgrant/Teamspeak-GO/wiki/Return-Types)
* [Logging](https://github.com/samuelgrant/Teamspeak-GO/wiki/Logging-&-Utils#logging) and [Utils](https://github.com/samuelgrant/Teamspeak-GO/wiki/Logging-&-Utils#utils)

## Commands
**Planned**

n/a

### Basic (Setup)
1. **[Connect](https://github.com/samuelgrant/Teamspeak-GO/wiki/Connect(ing-to-a-server))**
2. **[Login](https://github.com/samuelgrant/Teamspeak-GO/wiki/Login)**
* [IsConnected](https://github.com/samuelgrant/Teamspeak-GO/wiki/IsConnected-(TCP-Connection-to-the-server))
* [Disconnect](https://github.com/samuelgrant/Teamspeak-GO/wiki/Disconnect(ing-from-a-server))
* Exec (see below) 

### Server (Managing Virtual Servers)
3. **[Use](https://github.com/samuelgrant/Teamspeak-GO/wiki/Use-(Select-a-Virtual-Server))**
* [GlobalMessage](https://github.com/samuelgrant/Teamspeak-GO/wiki/GlobalMessage)
* [List](https://github.com/samuelgrant/Teamspeak-GO/wiki/List-(Servers))
* [Start](https://github.com/samuelgrant/Teamspeak-GO/wiki/Start-(a-Virtual-Server))
* [Stop](https://github.com/samuelgrant/Teamspeak-GO/wiki/Stop-(a-Virtual-Server))

### Channel Groups
* ChannelGroups
* SetChannelGroup
* ResetChannelGroup
* ChannelGroupMembers
* ChannelGroupPole

### Privilege Keys
* [TokensAdd](https://github.com/samuelgrant/Teamspeak-GO/wiki/TokensAdd-(Privilege-Key))
* [TokensDelete](https://github.com/samuelgrant/Teamspeak-GO/wiki/TokensDelete-(Privilege-Key))
* [TokensList](https://github.com/samuelgrant/Teamspeak-GO/wiki/Tokenslist-(Avaliable-Privilege-Keys))

### Server Groups
* ServerGroups
* [ServerGroupAdd](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupAdd)
* ServerGroupAddClient
* [ServerGroupCopy](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupCopy)
* [ServerGroupDel](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupDel)
* ServerGroupRemoveClient
* ServerGroupMembers
* ServerGroupPoke
* [ServerGroupByClientDbId](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupByClientDbId)


### User
* ActiveClients
* UserFindById
* UserFindByCustomSearch
* UserPoke
* UserDelete
* UserKickClients

### Custom Commands using Exec