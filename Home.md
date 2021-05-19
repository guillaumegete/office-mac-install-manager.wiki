# Why use Office Mac Install Manager?

A grade idea when using Jamf Pro or other MDM solutions on macOS is to provide an easy way for a Mac user to reinstall the apps directly from a Self Service app. It's great when troubleshooting an issue as it allows a one-click reinstall for a standard user of an app that may behave improperly.

However, it can be a bit cumbersome to manage different the different individual Office apps packages, as they are quite large. In fact, the whole Office package is much smaller than two of the individual app package. And it also means that each time you must update the Office package, you also have to think about re-uploading and changing each individual package for every Office app. From a sysadmin point of view, it can be quite of a mess to manage, as it means a lot more packages to manage (the full Office package is build with seven or eight different apps). 

Hopefully, there is another way! As the great [Paul Bowden](https://github.com/pbowden-msft/) from Microsoft explained, you can use a DeploymentExcluder plist using the com.microsoft.office domain to install only selected apps from Office.

So, I extrapolated a bit on this and provided a way to manage individual Office app installation using Jamf Pro by creating the proper Plist file for each install, modify the plist file to install _only_ the required app, install the app using the complete Office package, then delete the plist file.

The nice thing is that if you update the Microsoft Office package in Jamf Pro by replacing the original package, it will automatically be updated in all the different policies. No need to change the policies for each individual Office app!

Of course, this also means that when re-installing a single app, the end user will download a larger package. But I think this single annoyance is worth the change. Your mileage may vary, though.

# Requirements

- Jamf Pro
- Microsoft Office Mac installer, that you can download directly from [the Microsoft Mac Downloads page](https://macadmins.software)
- (Optional) Office Reset packages from [Office Reset](https://office-reset.com) (also managed by [Paul Bowden]).

# How to use this script?

1. Import [the script](https://github.com/guillaumegete/office-mac-install-manager/blob/0407dd05b37c928b23bffffff87cdf5ca05542a8/Office%20Mac%20Install%20Manager.sh) as a new script in Jamf Pro.
2. When creating the script, change Parameter 4 label to use this instead:
Office app Name (Word, Excel, PowerPoint, Outlook, OneDrive,Teams,AutoUpdate)
3. Import the full Microsoft Office installer PKG file in Jamf Pro.
4. (Optional) Import also the different Office Reset packages if you wish. #NOTE#: change the priority of the package so that it is higher than your Microsoft Office install package! You want to reset first the settings, then reinstall the app…
5. Create a new policy in Jamf Pro, with the following criterias:
* Trigger: None
* _Execution frequency_: *Ongoing*.
* _Packages_: Microsoft Office Business or Business Pro package 16.24 or later
* (Optional) If you wish, you can also use the appropriate Reset package for the individual app (i.e. Word-Reset PKG).
* _Scope_: whatever you want. 
* _Scripts_: Office_Mac_Install_Manager.sh. *YOU MUST SPECIFY PARAMETER $4 WITH THE NAME OF THE APP YOU WISH TO REINSTALL IN THIS POLICY*. Also, *you must select _BEFORE_ as your script priority*.
* _Maintenance_: Inventory update.
* _Files and Processes_: Execute command: `rm -f /Library/Preferences/com.microsoft.office.plist`
* _Self Service_: Select _Make the policy available in Self Service_ and set up appropriately for the specific app. Upload an icon, choose a proper description, etc.

And… There you go. Now open Self Service, and choose the individual app you want to reinstall. The preference file will be created, Office package will download but only the selected app should be installed.