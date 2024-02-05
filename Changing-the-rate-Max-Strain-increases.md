**This will require use of the [Dynamic Active Effects](https://foundryvtt.com/packages/dae) module.**

If you would like to change the rate that your character's maximum strain increases, this can be achieved with Active Effects and Class Advancements.

Edit the Talent Class, go to the Advancements tab, and Enable Configuration.  
![image](https://github.com/CeaneC/FoundryVTT-Talent/assets/43473593/2e7abbdd-b09f-47c8-89f5-573ba34e7ebb)

Set up a Numeric scale with your desired progression. In this example, the character's maximum strain increases by 1 every two levels.  
![image](https://github.com/CeaneC/FoundryVTT-Talent/assets/43473593/5f53d306-0bb9-483b-ba58-347cf451976b)

Create an Active Effect that overrides the `@flags.ceane-talent.strain.max` flag with the Identifier from the previous step.  
![image](https://github.com/CeaneC/FoundryVTT-Talent/assets/43473593/578b37a2-0969-41de-bd62-065c51557bcb)
