# Scour releases

Installers for Scour, a Windows 11 app that cleans, uninstalls, tunes and checks your PC.

**Download the newest version:** https://github.com/ersizzle/scour-releases/releases/latest/download/Scour-Setup.exe

(Or pick a version on the [Releases](https://github.com/ersizzle/scour-releases/releases) page.)

Once installed, Scour updates itself from here (from version 0.6.0 on): it checks shortly after it starts and every few hours, downloads a new version in the background, checks it against the fingerprint GitHub publishes, and asks to restart. Version 0.5.0 cannot update itself; install 0.6.0 over it once.

Scour asks for administrator rights when it starts; without them it runs in a limited mode. Processor temperature, fan speeds and voltages need the free PawnIO driver, which Scour offers to install from its System page.

Windows may warn that the installer is from an unknown publisher (it is not code-signed): choose More info, then Run anyway.
