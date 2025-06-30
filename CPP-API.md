# Call a specific function from any game - WIP

All functions you can see in  
UObjectHook > Main > "Specific UObject of your choice" > functions  
can be called directly from a c++ plugin. You'll first need to find what parameters the targeted function needs and what type it'll return.
You'll find these information by clicking on the targeted function.  

![image](https://github.com/user-attachments/assets/e2e4421b-9112-441c-bcc4-10a4c8fa5bb2)  

You'll need a dump of the sdk to include the right type to your code for the parameters and return value. For this go to :  
UObjectHook > Developer > Dump SDK  
You'll find the dumped sdk in AppData\Roaming\UnrealVRMod\YourGame\sdkdump  
You can also use Dumper7 UEVR plugin or UE4SS sdk dump function. 
I strongly suggest to use Dumper7 plugin since it have the cleanest and best output of the 3.  
  
Look up the targeted function inside the dump and get the information required to add the it to your code.  

![image](https://github.com/user-attachments/assets/2df1b278-5982-4fda-b8a9-feecf8085b43)  
![image](https://github.com/user-attachments/assets/0f0642bb-4ddf-460a-b28b-bd0af6e26160)

Fetch the object on which you want to call the function  

![image](https://github.com/user-attachments/assets/a6807d00-3ed7-4894-ac63-1b708c2a2414)

Call the function :   

**ScreenshotRequired_Wip
