## Remarks
Provides an array of virtual servers and their basic information


## Signature
### Params
n/a

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `serverlist` server query |
| []VirtualServer | See below
| error | |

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

## Example
```golang
res, err := client.List()
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
