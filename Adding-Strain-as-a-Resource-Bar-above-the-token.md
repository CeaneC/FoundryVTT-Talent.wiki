**This will require use of the [Dynamic Active Effects](https://foundryvtt.com/packages/dae) module.**

If you would like to add a resource bar above your token to show how much strain they've accumulated, you'll have to create an Active Effect and override one of the character's Resources.

Choose whether you would like to override Resource 1 (primary), Resource 2 (secondary), or Resource 3 (tertiary) from the character sheet.  
![image](https://github.com/CeaneC/FoundryVTT-Talent/assets/43473593/089abba3-560f-4790-a1a2-3cae9c6b7853)

Go to the Effects tab on the character sheet and add a new Active Effect. Then, go to the Effects tab and press the `+` icon to add two new effects.  
For the first effect, set the Attribute Key to `system.resources.primary.value`, the Change Mode to `Override`, and the Effect Value to `@flags.ceane-talent.strain.total`.  
For the second effect, set the Attribute Key to `system.resources.primary.max`, the Change Mode to `Override`, and the Effect Value to `@flags.ceane-talent.strain.max`.

![image](https://github.com/CeaneC/FoundryVTT-Talent/assets/43473593/c4a4fdfb-e93f-4652-93ee-1c3fbe8a2aab)

You can then set up the Resource Bar to work on the token:  
![image](https://github.com/CeaneC/FoundryVTT-Talent/assets/43473593/d78db5d4-39b7-4b9c-b655-91f62190beb7)


![image](https://github.com/CeaneC/FoundryVTT-Talent/assets/43473593/003c28c3-d07b-430c-ad1a-c12b436b5f02)
