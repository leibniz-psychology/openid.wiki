# Advanced Settings

## Enable legacy login:

This setting enables or disables the default OJS/OMP/OPS login. It is enabled by default, but  you can disable this setting to force users to log in using OpenID only.

Legacy login enabled | Legacy login disabled
--- | ---
![Legacy enabled](https://user-images.githubusercontent.com/7657717/98554125-a8f9ff80-22a0-11eb-8189-dacc3b39bb1a.jpg) | ![Legacy disabled](https://user-images.githubusercontent.com/7657717/98554129-a9929600-22a0-11eb-8991-46e022f1eae0.jpg)

## Disable "Account Connection":

This setting should only be activated if your journal has no user accounts besides the admin account and the admin account is already connected to an OpenID provider, because if this setting is activated, it is only possible to create new user accounts after the OpenID authentication process is finished. **This is only recommended for new Journals!**

Auth Process with enabled connection  |  Auth Process with disabled connection
--- | ---
Select: | Selection disabled
![](https://user-images.githubusercontent.com/7657717/98556433-52da8b80-22a3-11eb-8101-b8d103c04259.jpg) | ![](https://user-images.githubusercontent.com/7657717/98556440-540bb880-22a3-11eb-8721-94762ce50465.jpg)
If yes:| 
![](https://user-images.githubusercontent.com/7657717/98556436-53732200-22a3-11eb-83d2-f08182567ef5.jpg) |
If no | 
![](https://user-images.githubusercontent.com/7657717/98556438-540bb880-22a3-11eb-8ff1-568f19ba4359.jpg) |  

## Enable OpenID provider user data synchronization:

If this setting is enabled, the OJS/OMP/OPS user details will be overwritten by the transmitted OpenID user details. Currently this works only for first name, last name and email. If you want to prevent users from being able to change their personal information in multiple places, enable this and the corresponding read-only options.

## Plugin secret: 

This secret is used to hide the unique OpenID identifier in the HTML source code. It is also important for the next setting.

## Enable automatic API key generation

**It is not recommended to enable this setting at the moment.** At ZPID we want to combine multiple API's to build a dashboard for our users, therefore we implemented this function to auto-generate API keys. This function is not useable in normal circumstances.