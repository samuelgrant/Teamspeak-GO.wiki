# Teamspeak-GO Guide
Teamspeak-GO is a simple library is in the early stages of development. The library is intended to be used by GO applications that need to manage a Team Speak server through the query interface.

Because the Team Speak query uses Telnet data, server queries are transmitted using plain text and could be vulnerable to snoopers. For security reasons you use this library on the same server as your Team Speak server and keep traffic protected behind a firewall.

**Quick Reference Guides**
* A simple usage guide can be found in the project [read me](https://github.com/samuelgrant/Teamspeak-GO#simple-usage).
* [Return types](https://github.com/samuelgrant/Teamspeak-GO/wiki/Return-Types)
* [Logging](https://github.com/samuelgrant/Teamspeak-GO/wiki/Logging-&-Utils#logging) and [Utils](https://github.com/samuelgrant/Teamspeak-GO/wiki/Logging-&-Utils#utils)

## Basic Setup/Usage
1. Install a Team Speak server version 3.12.0 (or later)
2. Start the server with HTTP enabled `./ts3server query_protocols=raw,ssh,http,https`, or use Docker
3. Create an [API key](https://github.com/samuelgrant/Teamspeak-GO#creating-an-api-key)

<details>
    <summary>Docker Configuration</summary>

```yml
version: '3'
services:
    ts3:
        image: teamspeak
        command: ['ts3server', 'query_protocols=raw,ssh,http,https']
        ports:
            - 9987:9987/udp
            - 10011:10011
            - 30033:30033
            - 10080:10080
        environment:
            TS3SERVER_LICENSE: accept
```

</details>

The code below is a basic usage example and assumes you have imported `ts3 "github.com/samuelgrant/Teamspeak-GO"`
```golang
// These variables should come from environment variables and not be in your source code
  host, apikey := "localhost:10080": "<api key>"

  // Logging is disabled by default
  ts3.LoggingEnabled(true)

  // This needs to be done before you can make API calls
  ts3.ConfigureHttp(apiKey, host)

  // The default virtual server is 1
  // Override that at any time using the function below
  ts3.SelectVirtualServer(1)

  // Run a query but discard the results
  ts3.ServerGlobalMessage("Global text message sent to the server")

  // Run a query and handle the results
  qres, servers, err := ts3.ServersList()
  if err != nil || !qres.IsSuccess() {
    // handle error
  }
```
**[Create your own commands by using the get function](https://github.com/samuelgrant/Teamspeak-GO/wiki#func-get-custom-commands)**

## Commands
**Planned**

n/a

### Server (Managing Virtual Servers)
* [GlobalMessage](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGlobalMessage)
* [ServerStart](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerStart)
* [ServerStop](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerStop)
* [ServersList](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServersList)

### Channel Groups
* [ChannelGroups](https://github.com/samuelgrant/Teamspeak-GO/wiki/ChannelGroups)
* [ChannelGroupMembers](https://github.com/samuelgrant/Teamspeak-GO/wiki/ChannelGroupMembers)
* [ChannelGroupPoke](https://github.com/samuelgrant/Teamspeak-GO/wiki/ChannelGroupPoke)
* [SetChannelGroup](https://github.com/samuelgrant/Teamspeak-GO/wiki/SetChannelGroup)
* [ResetChannelGroup](https://github.com/samuelgrant/Teamspeak-GO/wiki/ResetChannelGroup)

### Privilege Keys
* [TokensAdd](https://github.com/samuelgrant/Teamspeak-GO/wiki/TokensAdd-(Privilege-Key))
* [TokensDelete](https://github.com/samuelgrant/Teamspeak-GO/wiki/TokensDelete-(Privilege-Key))
* [TokensList](https://github.com/samuelgrant/Teamspeak-GO/wiki/Tokenslist-(Avaliable-Privilege-Keys))

### Server Groups
**Manage Server Groups**
* [ServerGroups](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroups)
* [ServerGroupAdd](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupAdd)
* [ServerGroupCopy](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupCopy)
* [ServerGroupDel](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupDel)

**Manage Memberships**
* [ServerGroupsAddClient](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupsAddClient)
* [ServerGroupsRevokeClient](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupsRevokeClient)
* [ServerGroupMembers](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupMembers)
* [ServerGroupPoke](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupPoke)
* [ServerGroupByClientDbId](https://github.com/samuelgrant/Teamspeak-GO/wiki/ServerGroupByClientDbId)

### User
* [ActiveClients](https://github.com/samuelgrant/Teamspeak-GO/wiki/ActiveClients)
* [UserDelete](https://github.com/samuelgrant/Teamspeak-GO/wiki/UserDelete)
* [UserFindByDbId](https://github.com/samuelgrant/Teamspeak-GO/wiki/UserFindByDbId)
* [UserFindByCustomSearch](https://github.com/samuelgrant/Teamspeak-GO/wiki/UserFindByCustomSearch)
* [UserKickClients](https://github.com/samuelgrant/Teamspeak-GO/wiki/UserKickClients)
* [UserPoke](https://github.com/samuelgrant/Teamspeak-GO/wiki/UserPoke)

### func get (Custom Commands)
**get("path", isGlobal, queries)** is the magic that makes every function in this library work. You can use this function to create your own commands.

**Params**
| Name | Type | Description |
| ---- | ---- | ----------- |
| path | string | API URL Path (do not include the base), the path should match a command from [this document](https://github.com/samuelgrant/Teamspeak-GO/blob/master/docs/TeamSpeak%203%20Server%20Query%20Manual.pdf) | 
| globalCmd| bool | Generally speaking, this value should be false. It should only be sent to true if the command does not get sent to a specific virtual server (example, Serverstart, Serverstop, Serverlist, Serverversion) |
| Queries | []KeyValue | **OPTIONAL** array of key value pairs that appended to the path as a URL query string. |

**Returns**
| Type | Description |
| ---- | ----------- |
| *status | Query Response |
| string | string of JSON content that was returned by the API |
| error | |