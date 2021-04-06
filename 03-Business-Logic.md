## Invocation
The business logic is triggered by a minecraft command `/ragnarök start` or `/ragnarök toggle`, or you can make an API-call.

## Condition
To start the shutdown-sequence we have implemented a 2-factor-authorization.
The shutdown-sequence is only started, if at least one player is fullfilling the following two conditions when an entitled source executes the command:

1. The Player must have a specific "approval" permission (Authorization)
2. The Player must stay in a specific region (Conscious decision)

## Action
When the conditions are fullfilled, a sequence named "shutdown" is started. You can customize the sequence in the plugin's config.yml. In the default configuration the sequence leads to a minecraft server shutdown.

## Rollback (Cancel)
You can cancel a runnig sequence in one of the following ways:
1. Call `/ragnarök toggle`. This command checks the conditions.
2. Call `/ragnarök cancel`. This command checks the conditions.
3. Call `/ragnarök abort`. This command does NOT check the conditions.

Or you call the appropriate API-function.

## Notifications
The notification of the players is part of the shutdown sequence. If the shutdown is cancelled, another sequence "cancel" is called to notify the players that the server-shutdown will not occure.
There is a predefined permission "ragnarök.notify" so admins can get a special notification, e.g. containing the initator.

