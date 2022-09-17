A part which is used to communicate data between other modems.
!! This can't be used to access the web. !!

## Table of contents

### Methods
* [`void Modem:PostRequest(string domain, string data)`](#void-modempostrequeststring-domain-string-data)
* [`string Modem:GetRequest(string domain)`](#string-modemgetrequeststring-domain)
* [`void Modem:SendMessage(string data, int id)`](#void-modemsendmessagestring-data-int-id)

### Events
* [`Event "MessageSent" (string data)`](#event-messagesentstring-data)

___

## `void Modem:PostRequest(string domain, string data)`

> Posts `data` on domain `domain`. Lock your microcontroller to prevent the data from being stolen.

___

## `string Modem:GetRequest(string domain)`

> Gets the data listed on the `domain`.

___

## `void Modem:SendMessage(string data, int id)`

> Sends the given `data` cross region to all modems with the [NetworkId](#) `id`.

___

## `Event "MessageSent" (string data)`

> Fired when the Modem receives a message from another modem with the same [NetworkId](#).
