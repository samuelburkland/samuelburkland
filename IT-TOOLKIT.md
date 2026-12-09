# IT Support Toolkit

Practical Windows troubleshooting commands for checking installed software, investigating battery wear, and narrowing down recent errors.

- [Check an app version or available updates](#check-an-app-version-or-available-updates)
- [Update one app](#update-one-app)
- [Generate and open a battery report](#generate-and-open-a-battery-report)
- [Find recent Windows errors](#find-recent-windows-errors)

## Check an app version or available updates

**Command Prompt or PowerShell.** Lists app versions and available updates. WinGet must be installed and able to reach its configured sources.

```text
winget list --id VideoLAN.VLC --exact
winget list --upgrade-available
```

The first command looks up VLC by its exact package ID. Compare **Version** with **Available** when WinGet shows both. Substitute the ID of the app you’re checking.

[Microsoft Learn · WinGet list](https://learn.microsoft.com/en-us/windows/package-manager/winget/list) · [VLC package manifest](https://github.com/microsoft/winget-pkgs/tree/master/manifests/v/VideoLAN/VLC)

## Update one app

**Command Prompt or PowerShell.** Updates an installed app and may prompt for administrator approval. Close the app before updating it. On a managed device, follow your organisation’s software update process.

```text
winget upgrade --id VideoLAN.VLC --exact --source winget
```

`--id` and `--exact` target the VLC package. `--source winget` selects the WinGet community repository. Run the version check again after the update to confirm the installed version.

[Microsoft Learn · WinGet upgrade](https://learn.microsoft.com/en-us/windows/package-manager/winget/upgrade)

## Generate and open a battery report

**Command Prompt.** Writes an HTML report to your temporary folder and opens it after successful generation. Use an administrator Command Prompt if Windows reports a permissions error.

```bat
powercfg /batteryreport /output "%TEMP%\battery-report.html" && start "" "%TEMP%\battery-report.html"
```

Under **Installed batteries**, compare **Design capacity** with **Full charge capacity** for an estimate of battery wear. Use **Battery capacity history** to check for a trend. If you need to keep the report, save a copy outside `%TEMP%` and review its device details before sharing.

[Microsoft Learn · Powercfg options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options#batteryreport) · [Microsoft Learn · start](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/start)

## Find recent Windows errors

**PowerShell.** Reads the local System event log. The account needs read access to the log.

```powershell
$since = (Get-Date).AddHours(-24)
Get-WinEvent -FilterHashtable @{ LogName = 'System'; Level = 2; StartTime = $since } -MaxEvents 20 |
    Select-Object TimeCreated, Id, ProviderName, Message
```

Compare the provider, event ID, and time with the symptom you’re investigating. Shorten the time window if the failure is easy to reproduce. Review messages for device or account details before sharing.

[Microsoft Learn · Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent)
