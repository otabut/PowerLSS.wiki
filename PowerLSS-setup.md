### Install PowerLSS module

Copy the PowerLSS module to "**C:\Program Files\WindowsPowerShell\Modules\PowerLSS**"

### Configure PowerLSS (optional)

You can choose to start PowerLSS by using either :
 - full command-line
 - template configurations

If you plan to use template configurations, you can define configuration settings using the **Set-LSS_Configuration** cmdlet

### Copy script files

Copy your script files to the script folder. By default, this is the **PostInstall** folder under the module installation folder.

### Install PowerLSS scheduled task

Use the **Install-PowerLSS** cmdlet to set up the PowerLSS scheduled task

### Run PowerLSS

There are 3 options to run PowerLSS :
  - install PowerLSS scheduled task without the -NoStart switch. The PowerLSS scheduled task will start automatically just after the installation
  - use **Start-LSS_ScheduledTask** to start the PowerLSS scheduled task manually
  - just reboot the computer, the PowerLSS scheduled task will run automatically after reboot

