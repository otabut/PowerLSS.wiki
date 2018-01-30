To handle specific script extensions, you must follow several rules :
- create your own routine that must be called **Start-LSS_<_EXT_>Script.ps1** and placed in the **Functions** folder
- this routine must return a specially formated PSCustomObject