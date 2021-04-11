# Shutdown authorization

### ragnarök.acolyte
At least one of your server-admins need this permission to authorize the shutdown-sequence by standing inside the WorldGuard region.

# Command execution

###  ragnarök.command
Can use the ragnarök command itself. Without any other permissions, only "help" is available (default: op).

###  ragnarök.command.start
Can start a planned server shutdown by calling "/ragnarök start" (default: op).

### ragnarök.command.cancel
Can cancel a planned server shutdown by calling "/ragnarög cancel" (default: op).

### ragnarök.command.toggle:
Can start and cancel a planned server shutdown by calling "/ragnarök toggle" (default: op).

### ragnarök.command.status
Can query if a server shutdown is planned by calling "/ragnarök status" (default: op).

### ragnarök.command.abort
Can abort a planned server shutdown ignoring authorization by calling "/ragnarök abort" (default: op).

### ragnarök.command.reload
Can reload the sequences definitions from config by calling "/ragnarök reload" (default: op).

### ragnarök.command.debugenable
Can enable debug messages by calling "/ragnarök debugenable" (default: op).

### ragnarök.command.debugdisable
Can disable debug messages by calling "/ragnarök debugdisable" (default: op).

# Permission summaries

### ragnarök.command.*
Contains all the command-permissions listed before.

# Notify
### ragnarök.notify
The normal players get no information who has called Ragnarök. But this could be a relevant information for admins. So we defined a "ragnarök.notify" permission. You can use a "notify" action using this permission to sent a specific info to all admins containing this information as a placeholder.