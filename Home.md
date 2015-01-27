# How to install
* Download the .jar file from dev.bukkit.org/bukkit-plugins/homespawn
* Place the .jar file in your servers plugin folder
* Start the server
* Open the config folder in the HomeSpawn folder
* Edit it to your liking
* Reload or Restart the server to allow the changes to take affect

## Configs

You only need to worry about the Messages.YML and the config.YML

config.YML

ConfigVersion: Not Used Yet   As said this is not used yet but will be soon

AutoUpdate: true   This is used to disable downloading of updates

Metrics: true   This is used to disable the sending of data to mcstats.org

VIPHomesLimit: 3   Players with the homespawn.vip permission will only be able to have this many homes, this includes the default /home

AdminHomesLimit: 5  This is the same thing but for players with the homespawn.admin permission



Messages.YML

These are the messages sent to the player after commands are run. these can be edited to suit your language. more will be added as more commands and messages are added.

Home:

***  HomeSet: Home Set, You Can Now Use /home

 *** SentHome: Welcome Home

 *** NoHomeSet: You First Need To Set a Home With /sethome

***  HomeRemoved: Home Removed

***  LimitReached: Sorry But You have Reached The Max Limit Of Homes, Please Use /delhome To Remove A Home

Spawn:

***  NotSet: You First Need To Set a Spawn With /setspawn

***  SpawnSet: Spawn Set, You Can Now Use /spawn

***  SpawnNewSet: Spawn New Set, All New Players Will Be Sent To This Location

***  SentToSpawn: Welcome To Spawn

***  Removed: Spawn Removed!

Error:

***  Args: Too Little or Too Much Infomation

***  Args+: Too Much Infomation!

***  Args-: Not Enough Infomation