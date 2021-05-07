Welcome to the WarriorSim-Classic User Manual!

1. Installation.
Download and run the appropriate installer from https://github.com/Viido/WarriorSim-Classic/releases

Start the program using the created shortcut. The launcher is also located under the installation directory:
Windows: WarriorSim-Classic/WarriorSim-Classic.exe 
Linux: WarriorSim-Classic/bin/warriorsim-classic
macOS: WarriorSim-Classic.app/Contents/MacOs/WarriorSim-Classic

2. Usage

Configure the character's race, buffs, talents, items and rotation using the graphical user interface. Atleast 1 weapon needs to be equipped for the simulation to produce any results.
You can also configure the target's debuffs, armor and level. For multi-target simulation, check the multi-target option in Settings and configure the extra targets' level and armor.
The recommended amount of iterations is 100 000, which offers both high accuracy and relatively fast simulation.

3. Debugging
A "combat.log" file is generated each time the simulate button is clicked. 
The file contains ability breakdowns, average DPS and the time it took to complete the simulation.
If the amount of iterations is set to 1, the file also contains a detailed log of the combat events during the fight.
