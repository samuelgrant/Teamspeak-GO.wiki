## Remarks
Delete a privilege key


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| token | string | The privilege key token to be deleted (The same token you would consume in a TS client to gain permissions |

### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `privilegekeydelete token=%v` server query |
| error | |

## Example
```golang
res, err := client.TokensDelete(token)
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
