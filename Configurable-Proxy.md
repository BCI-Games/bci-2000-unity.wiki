The primary content of this package is the `ConfigurableBCI2000RemoteProxy`: a mono-behaviour script that will let you connect to, configure, and control a BCI2000 operator remotely. Configuration options are presented as serialized properties in the inspector streamline the setup process with some structure.

Basic Options
-
- Timeout: the timeout of the underlying tcp client in milliseconds; 0 for no timeout
- Terminate Operator on Disconnect: if the operator should be closed when `Disconnect()` is called, *including object destruction*
- Window Settings: display options to apply when starting a local operator

Startup Configuration
-
- Reset When Connected: if the operator should be reset once it is connected to, ready to be reconfigured as specified
  - ***this will wipe any existing configuration***
- Start Modules With Connection: if the specified modules should be started when a connection to the operator is established, *if configurable*
- Parameters, States, and Events: values to add to the configuration once connected, *if configurable*

Connection
-
- Auto Connect: if the remote proxy should connect to the bci2000 operator as soon as a connection is available after program start
- Start When Connected: whether or not to start an operator run once a connection is established
- Stop When Destroyed: whether or not to stop an operator run when the script is destroyed, *including program end*

Operator
-
- Auto Start Local Operator: whether or not to start a local operator with the program
- Operator Path: system path to the BCI2000 `Operator.exe` program
- Operator Address & Port: network address to start the operator listening to and thus connect over if `Auto Connect` is set