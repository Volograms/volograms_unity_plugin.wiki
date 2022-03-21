If when you run your Unity project with a VolPlayer component, and no vologram appears nor an error message in the Unity console, it is possible that there is an issue with the native libs. By default, log messages from the native libs are not printed to the Unity console. However, you can activate this logging through the `Debug Logging Options` at the bottom of the VolPlayer component inspector. 

**NOTE:** You **cannot** change these settings during runtime. You must select your logging preferences before running or building your project. 

- If your project is in Play Mode, please stop the project before changing these settings 
- Open the `Debug Logging Options` menu
- There are 3 types of log messages:
    - Interface: Functions relating to the bridging between Unity and native lib functions 
    - AV: Functions relating to the video texture of the vologram
    - Geom: Functions relating to the mesh data of the vologram 
- For each type, you can select which type of messages are sent to Unity through the dropdown selectors 

<img width="996" alt="Screenshot 2022-03-21 at 12 31 13" src="https://user-images.githubusercontent.com/68862565/159255699-e3e1c57d-51dc-4624-bc53-db288e40e790.png">

