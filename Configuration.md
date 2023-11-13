# What needs to be configured?
First of all, I would change the RCON Password, add permanent admins for players who should administrate the server.<br>
This can be done by editing the **configmanager.xml** file stored next to the plugin.<br>
```xml
<?xml version="1.0" encoding="utf-8"?>
<CSPraccConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <PluginAdmins>
    <string>steam_1:1:59504025</string> <!--Your SteamID-->
    <string>steam_1:1:12345678</string> <!--Your SteamID-->
  </PluginAdmins>
  <CommandAliases>
    <CommandAlias Alias=".cbot" Command=".crouchbot" /> <!--Command alias, can be added ingame with .alias .newCommandAlias .oldCommand-->
    <CommandAlias Alias=".fready" Command=".forceready" />
    <CommandAlias Alias=".funpause" Command=".forceunpause" />
    <CommandAlias Alias=".fp" Command=".funpause" />
  </CommandAliases>
  <RconPassword>secret</RconPassword> <!--password for !rcon_password, gain temporary admin access-->
  <LoggingFile>Logging.txt</LoggingFile> <!--if logging is enabled, use this file-->
  <SavedNades> <!-- Will be added using .save (GrenadeName)-->
    <SavedNade PlayerPositionX="1296" PlayerPositionY="32" PlayerPositionZ="-163.96875" PlayerAngleX="-32.933945" PlayerAngleY="-166.02422" PlayerAngleZ="0" Title="iw_spawn9" Description="No Description available!" Map="de_mirage" ID="1" />
  </SavedNades>
  <DemoManagerSettings>
    <DemoName>{Map}_{yyyy}_{MM}_{dd}_{mm}_{HH}_{ss}.dem</DemoName> <!--FileName of Demofile, supported placeholders are {Map} {yyyy} {MM} {dd} {mm} {HH} {ss} -->
    <RecordingMode>Automatic</RecordingMode> <!--Automatic or Manual demo recording, automatic means to start recording demo at match start-->
    <AutomaticUpload>false</AutomaticUpload> <!--ignored in current state of development-->
  </DemoManagerSettings>
  <Logging>false</Logging> <!-- enable logging-->
</CSPraccConfig>
```
<br>
