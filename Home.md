                  # Outlook Datafile usage is disabled on this computer [solved]

Currently, MS Outlook is the most popular email client that can be used by both regular and experienced users. You can save the complete data in two file formats like PST and OST. But sometimes, users may face different problems while using the MS Outlook application. One of the issues highlighted in Outlook 2016 is "The Outlook Datafile usage is disabled on this computer" So we're going to learn techniques to fix this issue in this blog.

We should know about this error first and foremost.

You can easily see this error message on Outlook's versions of 2016, 2013 and 2010. This error occurs when you add PST files to the data or add a new PST file. Therefore, there is nothing to worry about this error because it can be easily solved by disabling the "Prevent user from adding new data to an existing PST file" option.

## How to manually solve the “Outlook Error Outlook Data Files usage is Disabled”.

You can easily see this error message in 2016, 2013 and 2010 versions of Outlook. This error occurs when you add PST files to the data or add a new PST file. Therefore, there is nothing to worry about this error because it can be easily solved by disabling the"Prevent User from Adding New Data to Existing PST File" option.

## How to solve  “Outlook datafile usage is disabled on this Computer” error manually?


For the version of Outlook 2016, 2013, 2010, go through the following manual methods to resolve "Outlook Data Files Use is Disabled." This Outlook error message is disabled when you add PST files to your account or add a new PST file to your account.

Install the Office Administrative Template according to the MS Download Center Outlook version.
Now, open "Support for policy management" and choose the GPO to request custom settings. Click the Default Domain Policy right-click and select ' Edit. '
Next, open the Settings Outlook > > go to Options Outlook. Select "Other" from the Auto-Archive > > hit. Then enable the Auto-Archive Settings to disable data file > > deactivate.
Start the application Outlook and go to the settings for PST.
Then disable the "Prevent user from adding new data to existing PST file or avoid using Exclusive PST's sharing."
Finally, to apply the GPO instantly, run gpupdate and log in.

Sometimes, if you adjust the Outlook registries incorrectly, you may also be faced with this Outlook error, which does not allow you to add new PST files or data to the current PST file, and if you want to make any changes to your Outlook registry, I will recommend taking backups from the Outlook registry.

There are some situations where you may encounter an "Outlook PST file is disabled on this computer" error when you incorrectly adjust the Outlook registries. This does not allow you to add to the current PST file new PST files or data. So, I recommend taking outlook registry backups if you want to make any changes to your Outlook registries.

Points to keep in mind: 

Enable/prevent users from adding new data to an existing PST file properly.
Change the asset value to 0 in the PSTDisableGrow registry section to prevent a user from adding new content to an existing Outlook PST data file. To do this, please obey:

**Activate/prevent users properly from adding new data to an existing PST file.**

To prevent a user from adding new content to an existing Outlook PST data file, change the asset value to 0 in the PSTDisableGrow registry section. To do this, obey the following:

Open the Registry Editor in the beginning.
Search and go to the subkey of the registry below:

**HKEY_CURRENT_USER\Software\Policies\Microsoft\Office\.0\Outlook\PST**

[ Placeholder.0 shows the version of MS Outlook ]

Choose DWORD Value under the Edit menu>>.
Then type PSTDisableGrow > > > hit Enter key.
Next, right-click on the registry entry created by PSTDisableGrow > > select Modify.
Type 0, and then click OK in the Value databox.

Note: The PSTDisableGrow registry entry is set to the following values:

0 = Users can add new data to an existing PST file. That's the default.
1 = It is not possible to add new content to an existing PST file.

**Enable/prevent a user from correctly adding a new PST file.**

Change the DisablePST registry entry as a value to 0 to prevent a user from connecting to a single PST file. This will help you to fix outlook datafile is disabled on this computer. ' To do this, follow the following steps:

Open the Registry Editor in the top.
Search and go to the subkey of the registry:

**HKEY_CURRENT_USER\Software\Policies\Microsoft\Office\.0\Outlook\PST**

[ MS Outlook version of the.0 placeholder ]

Select DWORD Cost under the Edit menu>>.
Then enter the Enter key in DisablePST>>.
Next, right-click on the input of the registry created by DisablePST > > select Modify.
Type 0, and then click OK in the Value databox.

Note: The DisablePST registry entry is set to the following values:
0 =Users can add data files from PST. That's the default value.
1 = PST files cannot be added.
2 = Only PST data exchanged exclusively, such as SharePoint PST files, can be added by users.

If the manual approach is tricky or doesn't work for you, we'll advise you to go to an automated solution. The [Outlook PST repair](https://www.sysinfotools.com/recovery/pst-recovery.php) Utility can easily remove this blunder and get the job done in no time. To remove the error, the PST file has to be recovered and the recovered file has to be replaced by the previous file. Use the method below to retrieve a PST file.

**Conclusion:**

All manual approaches to fix the "Use of Outlook Data Files is Disabled" error have been mentioned. A direct way was also explained to avoid complexities of manual methods. 
