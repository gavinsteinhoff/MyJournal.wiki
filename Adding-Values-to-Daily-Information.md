Open the Models/DailyInfomationModels.cs file

Add your fields to the DailyInformationClass following format of the other items

Run `Add-Migration {changeDesc} -Context MyJournalContext` command from the Package Management Console. 

Run `Update-Database -Context MyJournalContext` command from the Package Management Console. 

You can then remake the controller, or add the new items to the controller and the views.


