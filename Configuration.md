All configuration is done in the default config file `plugins/Ragnarok/config.yml`. There is no way to change the configuration at runtime except the sequence definition (which can be reloaded using "/ragnarök reload").

# general
### enableAPI: false
If enabled, other Plugins can use the Ragnarök API.

### enableDebugOutput: false
If enabled, the LibSequence Debug-Messages are printed out to the server console.

# sequences
### shutdown
This sequence is called to check the authorization and shutdown the server.

### cancel
This sequence is called to check the authorization and cancel a running shutdown-sequence.

### abort
This sequence cancels a running shutdown-sequence without checking the authorization.
 

