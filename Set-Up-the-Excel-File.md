There are four things you need to do to your Excel file to use the BriargateExcel table manager.
1. Add TableManager.xlam to your Microsoft Add-Ins folder
2. Add a standard module 
3. Add a reference to TableManager.xlam
4. Allow access to the VBProject
## Add TableManager.xlam to Add-Ins
* Download the TableManager.xlam file from [GitHub](https://github.com/BriargateExcel/TableManager)
* Copy the file to your Microsoft Add-Ins folder. In my case, it's in `C:\Users\Owner\AppData\Roaming\Microsoft\AddIns`
## Add a Standard Module
* Open the Visual Basic window with Alt-F11
* Add the code labeled [Module1.bas](https://github.com/BriargateExcel/TableManager) to a new standard module
## Add a reference to TableManager.xlam
* Open the Developer Visual Basic window
* Open Tools then References
* Using Browse, locate the TableManager.xlam file in the Microsoft Add-Ins folder and select it
## Allow Access to the VBProject

