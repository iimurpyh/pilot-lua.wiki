A part which is used to communicate data between other modems.
!! This can't be used to access the web. !!

## Table of contents

### Methods
* [`void Modem:PostRequest(string domain, string data)`](#void-modempostrequeststring-domain-string-data)
* [`string Modem:GetRequest(string domain)`](#string-modemgetrequeststring-domain)
* [`void Modem:SendMessage(string data, int id)`](#void-modemsendmessagestring-data-int-id)
* [`string response, boolean success Modem:RealPostRequest(string domain, string data, boolean AsyncBool, function transformFunction, table optionalHeaders)`](#string-response-boolean-success-modemrealpostrequeststring-domain-string-data-boolean-asyncbool-function-transformfunction-table-optionalheaders)


### Events
* [`Event "MessageSent" (string data)`](#event-messagesentstring-data)

___

## `void Modem:PostRequest(string domain, string data)`

> Posts `data` on `domain`. ~~Locking microcontrollers prevents peeking.~~

___

## `string Modem:GetRequest(string domain)`

> Gets the data listed on `domain`.

___

## `void Modem:SendMessage(string data, int id)`

> Sends the given `data` cross region to all modems with the [NetworkId](#) `id`.

___

## `string response, boolean success Modem:RealPostRequest(string domain, string data, boolean AsyncBool, function transformFunction, table optionalHeaders)`

> Creates a real POST request to the world wide web. Uses [HttpService:PostAsync](https://create.roblox.com/docs/reference/engine/classes/HttpService#PostAsync) internally, so see that function for more information. Yields by default; if `AsyncBool` is true, it instead runs asynchronously, calling the function provided by `transformFunction` with information about the completed request.

___

## `Event "MessageSent" (string data)`

> Fired when the Modem receives a message from another modem with the same [NetworkId](#).
