# Getting Started

## Setting up Forge

You'll need to setup a modloader for your Minecraft instance. This mod uses Forge as its modloader. As such, you will need to setup Forge. **This will not work on Fabric. And no, I don't plan on supporting it in the future either. Don't ask about it.**

### Download Forge and install the mod

You can download forge from their official download page, found [here](http://files.minecraftforge.net). Download the version you want to modify. In this case, you should choose the latest version supported on the GitHub page. On the Forge downloads page, locate the download button for the Installer. You do not want the MDK, or anything else under the downloads page. 

You'll be redirected to an advertisement page (just let the timer go down, and press Skip. No, it isn't going to give you a virus. This is the only way they get paid unless you give them a donation.) Once the installer downloads, open the file and select "Install Client". Once it finishes, go into your `.minecraft` folder (usually under your AppData folder, ex. `C:\Users\<your username>\AppData\.minecraft`). Create a folder here called `mods`, and place the mod file in this folder. 

If by chance you can't open the Forge installer, then you probably need to install Java. Minecraft bundles its own JRE with the launcher but doesn't actually install it as an executable like normal programs are installed. You can go to [AdoptOpenJDK](https://adoptopenjdk.net/), select the version you need (Minecraft defaults with Java 8, although the mod should work on newer versions), and then select the JRE installer. The difference in the JRE and JDK installers is that the JRE is just a runtime; the JDK includes development utilities as well. Either one will work though, so if you need the JDK features you can also use it.

## Prepare the Minecraft Launcher (Optional, might not be required in your case)

By default, Forge will create its own Minecraft Launcher profile, and use the `mods` folder in your `.minecraft` folder. If you want to change any settings, set it to use a different version of Java, modify launch parameters, etc. you can from the Edit menu. Many times, you will have multiple modpacks and want to make different directories for each, to keep modpacks from conflicting. In this case, create a subfolder somewhere else on your drive and put your `mods` folder in here. Then set the profile to use that directory. 

## Launch the modded instance

Before clicking the Play button in your Minecraft Launcher, make sure you select the modded profile you made. Otherwise it'll launch the normal, Vanilla Minecraft instance instead of the modded one. 

## For those that are using v1.2.0+ on 1.16.4/1.16.5...
These builds have been compiled using Java 16. The reason behind this is because Minecraft 1.17+ will require Java 16. This means you need to install the Java 16 JRE/JDK, and not any earlier versions. If you load the mod and receive an error along the lines of "Immersive Weapons has class loading errors" with "java.lang.UnsupportedClassVersionError", chances are that you're not using Java 16. In addition to having Java 16, you also need to set two JVM arguments (copy-paste into the box directly under where you set your Java executable in the profile editor):
```
--add-exports=java.base/sun.security.util=ALL-UNNAMED
--add-opens=java.base/java.util.jar=ALL-UNNAMED
```
These newer versions are not compatible with 1.16.4. v1.2.0 will technically launch with 1.16.4, but you'll get errors regardless of your Java version, because Forge won't work on Java 16. You need Forge 36.1.4+ (which is 1.16.5) to launch with Java 16. 99% of your 1.16.4 mods will work on 1.16.5.