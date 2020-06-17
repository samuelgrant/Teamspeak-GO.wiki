## Remarks
Select a (or change the selected) virtual server

* **Most commands require you to select a virtual server**

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| sid | int | The server id (SID) of the server that is to be selected |
### Returns
| Type | Description | 
| ---- | ----------- |
| *QueryResponse | TeamSpeaks response to the `use` server query |
| error | |

## Example
```golang
res, err := client.Use(sid)
if err != nil || !res.IsSuccess {
  // Handle error or rejected server query 
}
  
```
