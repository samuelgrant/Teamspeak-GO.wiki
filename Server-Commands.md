The following commands **List**, **Start**, **Stop** or send a **Global Message** to the virtual servers:

## GlobalMessage("message")
Sends a message to server text channel. This message is visible to all users on the server regardless of their voice channel.

**{requires selected virtual server}**

**Example:**
```golang
address = "localhost:10011"
TSClient, err := Connect(address)
QueryResponse, err := TSClient.Authenticate("username", "password")
if err != nil {
    // Handle any errors
}
QueryResponse, err = TSClient.Use(1)
if err != nil {
    // Handle any errors
}
// Send a global message
QuerryResponse, err = TSClient.GlobalMessage("This is a message to all users on the selected virtual server")
if err != nil {
  // Handle any errors
}
```
**Params:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| msg  | string | Do not use white space characters such as`\n`. The string will be escaped. |

**Returns:**
| Name | Type | ---- |
| ---- | ---- | ---- |
|  QueryResponse | Type QueryResponse |	(see below)
| Error | Error	| |
```golang
type QueryResponse struct {
  Id      int64
  Msg     string
  Success bool
}
```
---
## List()
Returns a list of **Virtual Servers**

**Example:**
```golang
address = "localhost:10011"
TSClient, err := Connect(address)
QueryResponse, err := TSClient.Authenticate("username", "password")
if err != nil {
    // Handle any errors
}
QueryResponse, err = TSClient.Use(1)
if err != nil {
    // Handle any errors
}
// Get a of virtual server
[]VirtualServer, err = TSClient.List()
if err != nil {
  // Handle any errors
}
```
**Returns:**
| Name | Type | ---- |
| ---- | ---- | ---- |
|  VirtualServers | Type []VirtualServer |	(see below) |
| Error | Error	| |
```golang
type VirtualServer struct {
	Id                 int64
	Port               int64
	Status             string
	ClientsOnline      int64
	QueryClientsOnline int64
	MaxClients         int64
	Uptime             int64
	Name               string
	Autostart          bool
}
```
---

## Start(sid)
Start a virtual server, all users will be disconnected.

**Example:**
```golang
address = "localhost:10011"
TSClient, err := Connect(address)
QueryResponse, err := TSClient.Authenticate("username", "password")
if err != nil {
    // Handle any errors
}
QueryResponse, err = TSClient.Use(1)
if err != nil {
    // Handle any errors
}
// Start a virtual server
QuerryResponse, err = TSClient.Start(sid)
if err != nil {
  // Handle any errors
}
```
**Params:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| sid  | int | ID of the virtual server that will be turned on |

**Returns:**
| Name | Type | ---- |
| ---- | ---- | ---- |
|  QueryResponse | Type QueryResponse |	(see below)
| Error | Error	| |
```golang
type QueryResponse struct {
  Id      int64
  Msg     string
  Success bool
}
```
---

## Stop(sid)
Stop a virtual server, all users will be disconnected.

**Example:**
```golang
address = "localhost:10011"
TSClient, err := Connect(address)
QueryResponse, err := TSClient.Authenticate("username", "password")
if err != nil {
    // Handle any errors
}
QueryResponse, err = TSClient.Use(1)
if err != nil {
    // Handle any errors
}
// Stop a virtual server
QuerryResponse, err = TSClient.Stop(sid)
if err != nil {
  // Handle any errors
}
```
**Params:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| sid  | int | ID of the virtual server that will be shut down |

**Returns:**
| Name | Type | ---- |
| ---- | ---- | ---- |
|  QueryResponse | Type QueryResponse |	(see below)
| Error | Error	| |
```golang
type QueryResponse struct {
  Id      int64
  Msg     string
  Success bool
}
```

