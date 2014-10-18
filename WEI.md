Calculate WEI (Windows Experience Index) in Windows 8+:
 
In cmd, run: `winsat prepop`.
Then, in Powershell, run `Get-WmiObject -class Win32_WinSAT`
  
If `winsat prepop fails to generate much output, try `winsat formal`.
