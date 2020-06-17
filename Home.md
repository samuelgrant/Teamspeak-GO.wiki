# Teamspeak-GO Guide
Teamspeak-GO is a simple library is in the early stages of development. The library is intended to be used by GO applications that need to manage a Team Speak server through the query interface.

Because the Team Speak query uses Telnet data, server queries are transmitted using plain text and could be vulnerable to snoopers. For security reasons you use this library on the same server as your Team Speak server and keep traffic protected behind a firewall.

A simple usage guide can be found in the project [read me](https://github.com/samuelgrant/Teamspeak-GO#simple-usage).

## Commands
**Planned**

n/a

### Basic (Setup)
### Server (Managing Virtual Servers)
### Channel Groups
### PrivilegeKeys
### Server
### User


### Custom Commands using Exec

## Return Types
There is a verity of return types. Each function will return the return types that are most appropriate at the time. As well as the [golang error](https://blog.golang.org/error-handling-and-go) type, the library may also return:

### *QueryResponse
The QueryResponse struct will be returned once a function has sent a query to the Team Speak server and received a response. The QueryResponse is derived from the response provided by Team Speak when a query is executed `error id=0 msg=ok`.

```golang
type QueryResponse struct {
	Id        int64
	Msg       string
	IsSuccess bool
}
```
* **1. If `QueryResponse.IsSuccess` is false Team Speak rejected your command. Check the `QueryResponse.Msg` for additional context.**

* **2. Occasionally the library may omit the QueryResponse. This will occur if it is not appropriate to send the response or no server queries have yet been executed. In this case more details will be logged to the console if logging is enabled **

* **3. If the `QueryResponse.Id` is equal to `-1` the library has overridden this query response. This usually occurs if lots of queries have been executed and the library wants to provide more context. For example check out the [UserKickClients function](https://github.com/samuelgrant/Teamspeak-GO/blob/92de63091a1b192c9f7bf6aaa5538cb7f20bcb56/user.go#L137-L166)**
### Body (optional)
Some functions may return extra information as the second parameter (between *QueryResponse and error). The types returned depend on the context of the function. For example the ActiveClients function returns a `map[cldbid][]clid`. If you do not need this data, you can discard it using an underscore

```golang
qres, _, err := client.ActiveClients()
```

## Utils
The following utility functions are provided for your convenience.
```golang
// Reverses the Encode function
func Decode(s string) string {
	return decoder.Replace(s)
}
// Encodes a string so that it is 'Team Speak safe' by escaping punctuation characters (spaces, tabs, backspace, newlines etc).
func Encode(s string) string {
	return encoder.Replace(s)
}

// Returns the value of a key value pair in the format of
// `key=value`
func GetVal(s string) string {
    return strings.Split(s, "=")[1]
}
```