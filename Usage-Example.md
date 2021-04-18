## Simple Example
For a simple implementation, do the following: 
1. Create a region in WorldGuard and name it "ragnarok".
1. Give your player the permission "ragnarök.acolyte".
1. With your player move inside the region.
1. Execute "/ragnarök start" from the console or from a command block.
1. Give an administrator "ragnarök.notify" permission, so he can receive the admin-notifications.

## Results
Now you can see the result:
1. Broadcasts and titles are sent to all players to inform them about the comming server-shutdown.
1. The admins are receiving a notification
1. The login of new players is blocked
1. All players will be kicked from the server
1. The server executes its own shutdown procedure

# Remarks
* In the default sequence the time between invocation and shutdown is 60 seconds.
* You can customize the sequence in the plugin's config.yml.
* A player with the appropriate permission can cancel a running shutdown sequence.
* _Cancel_ and _Abort_ are also sequences which run to cancel the shutdown-sequence and notify the players about the shutdown cancellation.
* There can only be one shutdown-sequence running at the same time.
* The flags of the region do not matter (e.g. passthrough).
* The command is designed for use in a command block. You can use "/ragnarök toggle" to use the same command block for _start_ and _cancel_.
* The ChainResolver in LibSequence takes care that the Chain Player => Button => CommandBlock => Sequence gets resolved

