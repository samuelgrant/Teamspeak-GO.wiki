## Remarks
Delete a privilege key


## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| token | string | The privilege key token to be deleted - This is the token you would use in the client |

### Returns
| Type | Description | 
| ---- | ----------- |
| *status| Query Response |
| error | |

## Example
```golang
qres, err := client.TokensDelete(token)
if err != nil || !qres.IsSuccess() {
  // Handle error or rejected server query 
}
  
```
