# Process Event Listener
Credits to [deterministicj](https://github.com/deterministicj)

The Process Event Listener, once activated, allows to see which functions gets called by the game via process event. Useful to spot a specific function to hook for example.

To activate it, tick the checkbox under UEVR > Developer > Process Event Listener

![image](https://github.com/user-attachments/assets/b6c4af5d-b23e-40ae-8d78-302c6e65724d)

All the called function via process event will be displayed below in realtime. (Take a screenshot of your screen if too many functions are called too quickly. Or use something like Cheat Engine to pause the process).

You can also check which function of a specific class gets called by going directly on that UObject in UObjectHook > Main. Called functions will have a [Called] flag like this : 

![image](https://github.com/user-attachments/assets/6ef66448-fe68-4dd5-a6de-6ee31c233870)

Currently, the only way to reset these called flags is to restart the game.
