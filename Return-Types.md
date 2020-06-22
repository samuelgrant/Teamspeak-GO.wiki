There is a verity of return types. Each function will return the return types that are most appropriate at the time. As well as the [golang error](https://blog.golang.org/error-handling-and-go) type, the library may also return:

## *status
The **status** struct will be returned once a function has sent a query to the Team Speak server and received a response. The status struct is constructed from the response object recieved from Team Speak.

```golang
type status struct {
	Code    int    `json:"code"`
	Message string `json:"message"`
}

func (s status) IsSuccess() bool {
	return s.Message == "ok"
}
```
**Notes**
1. If `status.IsSuccess()` is false Team Speak rejected your command. Check the `status.Message` for additional context.

2. Occasionally the library may omit the status. This will occur if it is not appropriate to send the response or no server queries have yet been executed. In this case more details will be logged to the console if [logging](https://github.com/samuelgrant/Teamspeak-GO/wiki/Logging-&-Utils#logging) is enabled

3. If the `status.Code` is equal to `-1` the library has overridden this query response. This usually occurs if lots of queries have been executed and the library wants to provide more context. For example check out the [UserKickClients](https://github.com/samuelgrant/Teamspeak-GO/blob/bf77eb2208163f49f3560727ad0494207acfbe79/user.go#L143-L169) function.

## Body (optional)
Some functions may return extra information as the second parameter (between *status and error). The types returned depend on the context of the function. For example the ActiveClients function returns a `map[cldbid][]clid`. If you do not need this data, you can discard it using an underscore

```golang
qres, _, err := client.ActiveClients()
```