Welcome to the node-red-contrib-smartfritz wiki!
# Node-Konzept
Das SmartFritz-Package besteht aus 3 Nodes:
* FritzGetInfo
* FritzSet
* FritzGet

## FritzGetInfo
Inputs (Fritz-Box):
* IP-Adresse
* Benutzername (optional)
* Passwort

Outputs:
* SessionID (SID)
* Actuator identification number (AIN)

## FritzGetSwitchState
Inputs:
* SessionID (SID)
* Actuator identification number (AIN)


Outputs:
* State On = 1 / Off = 0 (State)
* ???

## FritzSetSwitchState
Inputs:
* SessionID (SID)
* Actuator identification number (AIN)
* State On = 1 / Off = 0 (State)

Outputs:
* State On = 1 / Off = 0 (State)


