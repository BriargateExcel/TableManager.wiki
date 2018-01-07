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
In order to run the CodeBuilder, you must make two changes.
* From Chip Pearson’s Programming The VBA Editor: First, you need to set a reference to the VBA Extensibility library. The library contains the definitions of the objects that make up the VBProject. In the VBA editor, go the the Tools menu and choose References. In that dialog, scroll down to and check the entry for Microsoft Visual Basic For Applications Extensibility 5.3. If you do not set this reference, you will receive a User-defined type not defined compiler error. [End Quote]
* In the Excel 2016 version that I’m using, under the File menu choose Options, then Trust Center, then Macro Options, and check the box next to Trust access to the VBA project object model. In your version of Excel you can search the Help file for “access to the VBA object model” and follow the instructions there.
* Again from Chip Pearson’s Programming The VBA Editor: CAUTION: Many VBA-based computer viruses propagate themselves by creating and/or modifying VBA code. Therefore, many virus scanners may automatically and without warning or confirmation delete modules that reference the VBProject object, causing a permanent and irretrievable loss of code. Consult the documentation for your anti-virus software for details. [End Quote]
