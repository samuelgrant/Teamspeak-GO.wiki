## Remarks
Authenticates with the server using a server query account. 
* Requires a connection to the server [see more](https://github.com/samuelgrant/Teamspeak-GO/wiki/Connect(ing-to-a-server))

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| username | string | server query username |
| password | string | server query password |
### Returns
| Type | Description | 
| ---- | ----------- |
| error | If no error is returned (`err == nil`), you successfully authenticated with the server |

## Example
```golang
  // These variables should come from environment variables and not be in your source code
  address, port, username, password := "localhost": "10011", "<query username>", "<query user password>"

  // Connect up here to get the `client` object

  // Login with the server
  err = client.Login(user, password)
  if err != nil {
 	log.Fatalf("Failed to authenticate with the server. %v", err)
  }
```
