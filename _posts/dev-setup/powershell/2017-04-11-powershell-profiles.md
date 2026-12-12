---
layout: post
author: Wouter Van Schandevijl
title:  "PowerShell profiles"
desc:   Where to find and how to reload the different PowerShell profiles.
date:   2017-04-11 20:00:00 +0200
img:
  url: powershell-profiles.png
categories: dev-setup
tags: [powershell,windows]
toc:
  title: PowerShell Profiles
  icon: icon-shell
last_modified_at: 2026-12-12
updates:
  - date: 2018-09-04 01:04:05 +0200
    desc: Updated locations for PowerShell Core
  - date: 2026-12-12
    desc: Added VSCode profile and reloading the PATH
redirect_from: /blog/productivity/powershell-profiles/
---


Reload PowerShell profile
```powershell
. $profile
```

<!--more-->

## PowerShell Core

The default location changed in PowerShell Core to  
```powershell
$home\Documents\PowerShell
```


<!--block1-->


## PowerShell


Profile locations
```powershell
# executes automatically
$home\Documents\WindowsPowerShell\profile.ps1

# executes with console host only
$home\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1

# executes with ISE only
$home\Documents\WindowsPowerShell\Microsoft.PowerShellISE_profile.ps1

# Visual Studio Package Manager Console
$home\Documents\WindowsPowerShell\NuGet_profile.ps1

# Visual Studio Code
$home\Documents\PowerShell\Microsoft.VSCode_profile.ps1
```

When `. $profile` doesn't quite cut it.

```powershell
function Reload-Profile {
	@(
		$Profile.AllUsersAllHosts,
		$Profile.AllUsersCurrentHost,
		$Profile.CurrentUserAllHosts,
		$Profile.CurrentUserCurrentHost
	) | % {
		if (Test-Path $_) {
			Write-Verbose "Reloading $_"
			. $_
		}
	}
}
```


## Reload the PATH

Installed something and it's not in your `$env:PATH` yet?
No need to open a new terminal:

```powershell
$env:PATH = [System.Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path", "User")
```

And to check what's in there:

```powershell
$env:PATH.Split(";") | Where-Object { $_ -like "*python*" }
```
