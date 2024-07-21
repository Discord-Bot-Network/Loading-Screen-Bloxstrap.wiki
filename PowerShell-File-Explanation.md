---

# [Loading Screen Bloxstrap](https://github.com/KraoESPfan1n/Loading-Screen-Bloxstrap)

[![VLC](https://img.shields.io/badge/VLC-Info-orange)](https://www.videolan.org/vlc/features.html)
[![Roblox](https://img.shields.io/badge/Roblox-Running-gray)](https://www.roblox.com/)

This script automates the playback of a video using VLC when Roblox is detected to be running.

## Script Explanation

### Initial Configuration
```powershell
# Path to the video you want to play
$videoPath = "[INSERT VIDEO PATH]"
$vlcPath = "C:\Program Files\VideoLAN\VLC\vlc.exe"
```
- **$videoPath**: Specifies the path to the video file you want VLC to play.
- **$vlcPath**: Specifies the path to the VLC executable.

### Define P/Invoke Methods
```powershell
Add-Type @"
using System;
using System.Runtime.InteropServices;
public class User32 {
    [DllImport("user32.dll")]
    public static extern IntPtr GetForegroundWindow();

    [DllImport("user32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    public static extern bool ShowWindow(IntPtr hWnd, int nCmdShow);
}
"@
```
- **Add-Type**: Adds a .NET type to the PowerShell session, enabling the use of methods from `user32.dll`.
- **GetForegroundWindow**: Retrieves a handle to the window that is currently in the foreground.
- **ShowWindow**: Changes the visibility state of the specified window.

### Minimize Current PowerShell Window
```powershell
$hwnd = [User32]::GetForegroundWindow()
[User32]::ShowWindow($hwnd, 6)
```
- **$hwnd**: Stores the handle to the current PowerShell window.
- **ShowWindow($hwnd, 6)**: Minimizes the current PowerShell window using the handle:

<p align="left">
    <img src="https://github.com/KraoESPfan1n/Loading-Screen-Bloxstrap/blob/main/images/0721.gif" width="640" height="360">
</p>

### Configure Full-Screen Playback
```powershell
$fullscreen = $true
if ($fullscreen) {
    $vlcArgs = "--fullscreen --play-and-exit `"$videoPath`""
} else {
    $vlcArgs = "--play-and-exit `"$videoPath`""
}
```
- **$fullscreen**: A boolean variable to control full-screen playback.
 - examples:

**$fullscreen = $true:**

<p align="left">
    <img src="https://github.com/KraoESPfan1n/Loading-Screen-Bloxstrap/blob/main/images/fullscreen.gif" width="640" height="360">
</p>

**$fullscreen = $false:**

<p align="left">
    <img src="https://github.com/KraoESPfan1n/Loading-Screen-Bloxstrap/blob/main/images/no-fullscreen.gif" width="640" height="360">
</p>

- **$vlcArgs**: Constructs the argument string for VLC based on the value of `$fullscreen`.

### Check if Roblox is Running
```powershell
function Is-RobloxRunning {
    $robloxProcesses = @("RobloxPlayerBeta", "RobloxStudioBeta")
    foreach ($process in $robloxProcesses) {
        if (Get-Process -Name $process -ErrorAction SilentlyContinue) {
            return $true
        }
    }
    return $false
}
```
- **Is-RobloxRunning**: A function that checks if either "RobloxPlayerBeta" or "RobloxStudioBeta" processes are running.
- **Get-Process -Name $process**: Checks for running processes with the given names.

### Wait for Roblox to Start
```powershell
while (-not (Is-RobloxRunning)) {
    Start-Sleep -Seconds 1
}
Start-Sleep -Seconds 5
```
- **while (-not (Is-RobloxRunning))**: Loops until Roblox is detected to be running.
- **Start-Sleep -Seconds 1**: Pauses the script for 1 second in each iteration of the loop.
- **Start-Sleep -Seconds 5**: Waits an additional 5 seconds to ensure Roblox has fully started.

### Start VLC and Play the Video
```powershell
$vlcProcess = Start-Process -FilePath $vlcPath -ArgumentList $vlcArgs -PassThru
$vlcProcess.WaitForExit()
```
- **Start-Process -FilePath $vlcPath -ArgumentList $vlcArgs -PassThru**: Starts VLC with the specified arguments and returns the process object.
- **$vlcProcess.WaitForExit()**: Waits for VLC to exit after playing the video.

### Force Close VLC if Still Running
```powershell
if (Get-Process -Id $vlcProcess.Id -ErrorAction SilentlyContinue) {
    Stop-Process -Id $vlcProcess.Id -Force
}
```
- **Get-Process -Id $vlcProcess.Id**: Checks if the VLC process is still running.
- **Stop-Process -Id $vlcProcess.Id -Force**: Forcefully stops the VLC process if it is still running.

---

We hope this guide is helpful! Feel free to contribute with improvements and suggestions.