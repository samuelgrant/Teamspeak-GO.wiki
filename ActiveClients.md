## Remarks
List the clients that are connected to the server

**Notes:**
1. In this instance clients refers to active connections not unique users

## Signature
### Params
N/A


### Returns
| Type | Description | 
| ---- | ----------- |
| *status| Query Response |
| *map[int64]int64| A map of active session IDs. The map key is the CLDBID (Client Database ID) |
| error | |


## Example
```golang
qres, sessions, err := client.ActiveClients()
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```
