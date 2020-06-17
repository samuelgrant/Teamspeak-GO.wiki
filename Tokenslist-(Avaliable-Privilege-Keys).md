## Remarks
List the privilege keys that have not been consumed or deleted

## Signature
### Params
n/a

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `privilegekeydelete token=%v` server query |
| *[]PrivilegeKey | An array of Privilege Keys (see below) 
| error | |

```golang
type PrivilegeKey struct {
	ChannelId    int64 // 0 if the token is for a server group
	Description  string
	GroupId      int64 
	Token        string 
	Type         string // 0 - Server Group | 1 - Channel Group
	CustomFields map[string]string // Custom user properties, useful for setting a DatabaseID from an external auth tool (see TokensAdd page)
}
```

## Example
```golang
res, privilegeKeys, err := client.Tokenslist()
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
