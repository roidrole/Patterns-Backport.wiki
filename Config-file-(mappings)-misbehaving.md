To fix, there are two ways : 
1. Restart the game and run /patternbanners:configupdate
2. Edit them manually as follows : 
    - A mapping takes the form 

    ```coffee 
    [int]:{
       hash:[string],
       name:[string],
       meta:[int]
    }
    ```

    - the two ints must be the same and be unique (no duplicate). 
    - The hash links to the pattern added to the banner. It can't be modified and shouldn't be duplicated.
    - The name is used for appearance and localization.