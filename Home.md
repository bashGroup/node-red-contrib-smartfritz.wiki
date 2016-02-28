Welcome to the node-red-contrib-smartfritz wiki!
# Lib-API
* Get the session ID (getSessionID)
* Get the switch (FRITZ!DECT 200) State (getSwitchState)
* Set the switch (FRITZ!DECT 200) ON (setSwitchOn)
* Set the switch (FRITZ!DECT 200) OFF (setSwitchOff)
* Get the switch (FRITZ!DECT 200) Power (getSwitchPower)
* Get the switch (FRITZ!DECT 200) Energy (getSwitchEnergy)
* Get the switch (FRITZ!DECT 200) List (getSwitchList)
* Get the DeviceListInfos (FRITZ!DECT 200) as XML (getDeviceListInfos) >FritzOS 6.10
* Get the phone list (getPhoneList)
* Set the guest wlan (setGuestWLan)
* Get the guest wlan settings (getGuestWLan)

# Node-Konzept
Das SmartFritz-Package besteht aus 3 Nodes:
* FritzGetInfo
* FritzSet
* FritzGet

! Eigentlich sollte der Anwender nichts von Session IDs etc. wissen. IP sollte reichen...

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


