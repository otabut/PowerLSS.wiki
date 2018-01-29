### Install PowerLSS module

Copy the PowerLSS module to "**C:\Program Files\WindowsPowerShell\Modules\PowerLSS**"

### Configure PowerLSS

You can define configuration settings using the **Set-LSS_Configuration** cmdlet and define this configuration as current with **Set-LSS_CurrentConfiguration**. 

If you don't, PowerLSS will use default values for settings.

This is the default setup for PowerLSS.

Then, you can create additional configurations and switch between them when needed by using **Set-LSS_CurrentConfiguration**.

Or, for an advanced use, when the PowerLSS scheduled task will be created, you can modify it manually and define arguments values that suits your use case.

### Copy script files

Copy your script files to the script folder. By default, this is the **PostInstall** folder under the module installation folder.

### Install PowerLSS scheduled task

Use the **Install-PowerLSS** cmdlet to create the PowerLSS scheduled task

### Run PowerLSS

There are 3 options to run PowerLSS :
  - install PowerLSS scheduled task without the **-NoStart** switch. The PowerLSS scheduled task will start automatically just after the installation
  - use **Start-LSS_ScheduledTask** to start the PowerLSS scheduled task manually
  - just reboot the computer, the PowerLSS scheduled task will run automatically after reboot

