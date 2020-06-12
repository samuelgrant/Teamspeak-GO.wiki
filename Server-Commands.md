# Server Commands
// TODO: Simple usage instructions


## Setup Comamnds
Before you can execute sever query commands you must create a connection and authenticate with your server. Most commands will require you to have selected a virtual server, these commands will have the notation **{requires selected virtual server}**.

The following setups should be completed in order:
1.	Connect
2.	Authenticate
3.	Select a VirtualServer

### Connect("address:port")
Creates a TCP connection to the specified server.

**Example:**
```golang
address = "localhost:10011"
TSClient, err := Connect(address)
```

**Params:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| address | string | The URL **OR** IP address of the teamspeak server. If a port is not specified the default port `10011` is used |

**Returns:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| TSClient | Conn | TCP Connection that is connected to the server. |
| Error | Error | |
---

### Authenticate("username", "passwd")
Authenticate to the server using a server query account
**Example:**

```golang
address = "localhost:10011"
TSClient, err := Connect(address)
// Authenticate with the server
QueryResponse, err := TSClient.Authenticate("username", "password")
if err != nil {
    // Handle an error
}
```

**Params:**
| Name | Type | ---- |
| ---- | ----   | ---- |
| user | string | Server Query username |
| passwd | string | Server Query password |

**Returns:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| QueryResponse | Type QueryResponse | (see below) |
| Error | Error | |
```golang
type QueryResponse struct {
  Id      int64
  Msg     string
  Success bool
}
```
---

### Use(sid)
Selects a virtual server. This command can be used to switch servers at any time

**Example:**
```golang
address = "localhost:10011"
TSClient, err := Connect(address)
QueryResponse, err := TSClient.Authenticate("username", "password")
if err != nil {
    // Handle any errors
}
// Select the virtual server
QueryResponse, err = TSClient.Use(1)
if err != nil {
    // Handle any errors
}
```
**Params:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| sid  | int  | Virtual server ID |

**Returns:**
| Name | Type | ---- |
| ---- | ---- | ---- |
| QueryResponse | Type QueryResponse | (see below) |
| Error | Error | |
```golang
type QueryResponse struct {
  Id      int64
  Msg     string
  Success bool
}
```
---


## GlobalMessage("message")
## List()
## Start(sid)
## Stop(sid)

