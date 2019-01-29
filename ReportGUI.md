ReportGUI is a graphical front-end for the BroadbandForum (BBF) Report Tool to generate reports from CWMP XML and USP XML data model files defined by [Broadband Forum](https://www.broadband-forum.org/standards-and-software/technical-specifications/tr-069-files-tools), running under Windows (XP, Vista, 7, 8, 10). 

### Installation
The tool comes as a Windows installer ReportGuiSetup.exe, which also includes the BBF Report Tool as a Windows executable. For installation execute the installer and follow the instructions.

The latest version of the Installer is available [here](https://github.com/KWich/cwmp-xml-tools/blob/master/ReportGui).


### Usage ###
To generate reports select the XML file with the compliant BBF data model to be processed with the "Select" button or with the "File"->"Open" menu option.

In the Standard Report mode, then select one of the offered predefined reports to be generated. With the "Generate Report" button the report generation is started. The report.exe output from the generation is displayed in the log window, the generated report itself is stored in the output directory.

If the setting "Settings"->"Open generated file" is activated (default) the generated report file is opened immediately within the default application.

The GUI stores a list of last used XML files, which can be selected over the drop down file menu. Also if "Show report" is pressed, the GUI checks if report is valid and warns if an outdated report is opened. 

The Expert Report Mode allows define special reports, by using more specific options of the "report.exe" tool. All selected settings are stored in the ReportGui.ini file and are available again for the next session. Profiles can be created to save a specific set of settings for later use.

Tool tips provide help for all selectable options, input fields and buttons, hover the mouse over any field to display them. 

### Upgrade ###

To determine if there are upgrades available use the internal function "Help" -> "Check for updates".

* If a new version of the ReportGui is found, the tool offers the option to go to the web page for download. To install the new version of the ReportGUI download the installer and simply run the Windows installer ReportGuiSetup.exe again.
* If a new version of the report.exe file is found the tool offers the option to download the new version and replace the existing version. A backup of the old version is created and can be reactivated with the option "Help" -> "Restore report.exe from backup"

### Help ###

For more details refer to the included help options. If errors or problems are detected use the internal feedback function which generates an e-mail with some (editable) debug information.

### Troubleshooting ###

* If the download of XML files from the BBF site fails, please verify if the "INI" file contains these settings (option "Settings"-"Open INI file in external editor"):
    [Web]
    USPXMLRepository=http://usp-data-models.broadband-forum.org/
    CWMPXMLRepository=https://cwmp-data-models.broadband-forum.org/
    If these are missing either delete the "INI" file to force the use of the default "INI" or manually add them.

* If no report is generated:
   * Check if the output directory exists and is writable. To display the current output directory the option "Settings" - "Show current settings" can be used.
   * Verify if the GUI finds the "report.exe" program. 
     Call "Help"-"ReportTool" and check if the help information from the "report.exe" is displayed, If this does not display anything, the GUI can't find the report.exe. In this case check if the correct report.exe is referenced with 
   "Settings"- "Show current settings" (the default one is in the program directory).

* If the update function does not find anything or reports invalid URLS:
    Run ReportGUI and open the INI file with "Settings"-"Open INI file in Editor". In the section [WEB] delete all entries, except the two lines which start with USPXMLRepository or CWMPXMLRepository (If these are deleted by accident the tool will prompt after the next start for the global include directories).