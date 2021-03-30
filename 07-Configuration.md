All configuration is done in the default config file `plugins/Ragnarok/config.yml`. There is no way to change the configuration at runtime except the sequence definition (which can be reloaded using "/ragnarök reload").

# general
### enable-api: true
If enabled, other Plugins can use the Ragnarök API.

## actions-are-private: true
Protect the following actions from beeing executed in other sequences not defined in the Ragnarök's config.yml
* block-new-logins
* kickall
* shutdown

# protection

## region: ragnarok
The name of the WorldGuard region which should be used for authorization.

## permission: ragnarök.acolyte
The name of the permission (in the minecraft permission system) which should be used for authorization.

# sequences
### shutdown
This sequence is called to notify the players and initiate the server shutdown.

## cancel
This sequence is called to notify the players that the shutdown is cancelled.

