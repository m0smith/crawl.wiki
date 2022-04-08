Properties of the messages in the queue
* ClientId: The [client](Client) id of the sender.  Each [client](Client) is registered
* GameStateId: Passed to the listeners with each update.  Messages will be ignored if they don't have the expected GameStateId