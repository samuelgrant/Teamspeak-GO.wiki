## Remarks
Establishes a TCP connection to a TeamSpeak server. 

## Signature
### Params
| Name | Type | Description |
| ---- | ---- | ----------- |
| address | string | The IP address/URL of the TeamSpeak server. If a port is not specified the default port of `10011` will be used |
### Returns
| Type | Description | 
| ---- | ----------- |
| *Conn | A struct that provides access to the various functions around the library. |
| error | |

## Example
```golang
  // These variables should come from environment variables and not be in your source code
  address, port, username, password := "localhost": "10011", "<query username>", "<query user password>"

  // Library logging is disabled by default, you can change this setting at any time using the function below
  ts3.LoggingEnabled(true)

  // Connect the library to your Team Speak server and get a connection object
  client, err := ts3.Connect(address + ":" + port)
  if err != nil {
    // Handle errors here.
    // If an error has occurred here you cannot go any further until you fix the problem
  }
```
