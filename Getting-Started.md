# Getting Started

## Setting up Forge

You'll need to setup a modloader for your Minecraft instance. This mod uses Forge as its modloader. As such, you will need to setup Forge. **This will not work on Fabric. And no, I don't plan on supporting it in the future either. Don't ask about it.**

### Download Forge and install the mod

You can download forge from their official download page, found [here](http://files.minecraftforge.net). Download the version you want to modify. In this case, you should choose the latest version supported on the GitHub page. On the Forge downloads page, locate the download button for the Installer. You do not want the MDK, or anything else under the downloads page. 

You'll be redirected to an advertisement page (just let the timer go down, and press Skip. No, it isn't going to give you a virus. This is the only way they get paid unless you give them a donation.) Once the installer downloads, open the file and select "Install Client". Once it finishes, go into your `.minecraft` folder (usually under your AppData folder, ex. `C:\Users\<your username>\AppData\.minecraft`). Create a folder here called `mods`, and place the mod file in this folder. 

If by chance you can't open the Forge installer, then you probably need to install Java. Minecraft bundles its own JRE with the launcher but doesn't actually install it as an executable like normal programs are installed. You can go to [Adoptium](https://adoptium.net/), select the version you need (see [Addendum 1](https://github.com/AnonymousHacker1279/ImmersiveWeapons/wiki/Getting-Started/#addendum-1)), and then select the JRE installer. The difference in the JRE and JDK installers is that the JRE is just a runtime; the JDK includes development utilities as well. Either one will work though, so if you need the JDK features you can also use it.

## Prepare the Minecraft Launcher (Optional)

By default, Forge will create its own Minecraft Launcher profile, and use the `mods` folder in your `.minecraft` folder. If you want to change any settings, set it to use a different version of Java, modify launch parameters, etc. you can from the Edit menu. Many times, you will have multiple modpacks and want to make different directories for each, to keep modpacks from conflicting. In this case, create a subfolder somewhere else on your drive and put your `mods` folder in here. Then set the profile to use that directory. 

## Launch the modded instance

Before clicking the Play button in your Minecraft Launcher, make sure you select the modded profile you made. Otherwise it'll launch the normal, Vanilla Minecraft instance instead of the modded one. 

## Addendum 1
Minecraft 1.17 uses Java 16 by default. As such, any release of Immersive Weapons for 1.17+ will be using Java 16. If you are playing on 1.17.1 (which you should, see the [support table](https://github.com/AnonymousHacker1279/ImmersiveWeapons#version-support)), you will need to have Java 16 installed. 

If you are still playing on a pre-1.17.1 version, you can use any Java version from 8-16 (if you're using Java 16, see [Addendum 2](https://github.com/AnonymousHacker1279/ImmersiveWeapons/wiki/Getting-Started/#addendum-2)). 

## Addendum 2
**This is important if you are playing an Immersive Weapons version between v1.2.x and v1.3.x, or planning to use Java 16.**  
**Otherwise, it is unimportant information. If your use case is from using versions v1.2.x-v1.3.x, you need to update instead.**  

Builds v1.2.x-v1.3.x were built with Java 16. This means you need to install the Java 16 JRE/JDK, and not any earlier versions. If you load the mod and receive an error along the lines of "Immersive Weapons has class loading errors" with "java.lang.UnsupportedClassVersionError", chances are that you're not using Java 16. In addition to having Java 16, you also need to set two JVM arguments (copy-paste into the box directly under where you set your Java executable in the profile editor):
```
--add-exports=java.base/sun.security.util=ALL-UNNAMED
--add-opens=java.base/java.util.jar=ALL-UNNAMED
```
**Please note that the last version for 1.16.5, v1.4.x, does not require Java 16 and will run on Java 8-16.**