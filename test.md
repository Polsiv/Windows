Telemetry

```powershell
$regView = [Microsoft.Win32.RegistryView]::Registry64
$dword   = [Microsoft.Win32.RegistryValueKind]::DWord
$string  = [Microsoft.Win32.RegistryValueKind]::String
$hklm    = [Microsoft.Win32.RegistryKey]::OpenBaseKey([Microsoft.Win32.RegistryHive]::LocalMachine, $regView)
$hkcu    = [Microsoft.Win32.RegistryKey]::OpenBaseKey([Microsoft.Win32.RegistryHive]::CurrentUser, $regView)

$hklm.CreateSubKey('SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System').SetValue('VerboseStatus', 1, $dword)
$hklm.CreateSubKey('SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System').SetValue('DisableStartupSound', 1, $dword)
```

```
https://massgrave.dev/
```