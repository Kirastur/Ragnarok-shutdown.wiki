## /ragnarök start
Checks if all conditions are fullfilled (authorization). Then starts the sequence "shutdown" taken from the plugin's config.yml.

## /ragnarök cancel
Checks if all conditions are fullfilled (authorization). Then cancels the sequence "shutdown" and start another sequence "cancel".

## /ragnarök toggle
Checks if all conditions are fullfilled (authorization). If the shutdown-sequence is currently running, it calls "cancel". If not, it calls "start" instead.

## /ragnarök status
Print a short statement if there is a shutdown-sequence currently running.

## /ragnarök abort
Cancel the sequence "shutdown" and start another sequence "cancel". The conditions are not checked.

## /ragnarök reload
Reload the sequences from the plugin's config.yml.

## /ragnarök debugenable
Enable additional debug messages on the server console.

## /ragnarök debugdisable
Disable the additional debug messages on the server console.

## /ragnarök help
Print a list of subcommands the player is authorized to use.
