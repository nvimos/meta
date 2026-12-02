# Can Windows Defender be made to ignore paths in the build environment?

Yes — but on GitHub-hosted `windows-latest` it is already done, so Defender is almost certainly not what is slowing the build down.

## On GitHub-hosted runners: Defender is effectively off

The `windows-latest` image build runs `images/windows/scripts/build/Configure-WindowsDefender.ps1`, which before the VM is handed to the job sets:

```powershell
@{DisableRealtimeMonitoring    = $true}
@{DisableIOAVProtection        = $true}
@{DisableScriptScanning        = $true}
@{DisableBehaviorMonitoring    = $true}
@{DisableArchiveScanning       = $true}
@{ScanAvgCPULoadFactor = 5; ExclusionPath = @("D:\", "C:\")}   # entire drives
```

plus passive mode (`ForceDefenderPassiveMode=1`). Exclusions already cover all of `C:\` and `D:\`, including `D:\a\...` (the workspace), `C:\hostedtoolcache` and `C:\npm`.

Consequences:

- Adding `Add-MpPreference -ExclusionPath $env:GITHUB_WORKSPACE` in a workflow is harmless but pointless, and is discarded when the VM dies.
- If an explicit exclusion is wanted anyway (e.g. a custom image), it works because the runner is admin with UAC off:

```yaml
- name: Defender exclusions
  shell: pwsh
  run: |
    Add-MpPreference -ExclusionPath $env:GITHUB_WORKSPACE, "$env:RUNNER_TEMP", "C:\hostedtoolcache"
    Get-MpPreference | Select-Object -ExpandProperty ExclusionPath
```

- If Windows jobs are slower than `ubuntu-latest`, the cause is the 2-vCPU box plus NTFS/ReFS and Windows process-spawn overhead, not antivirus scanning. The real fixes are a larger runner, caching, or moving the job to Linux.

## On a self-hosted runner or a build VM

Defender is live there, and exclusions are the standard `Add-MpPreference` route:

```powershell
# Run elevated. Applies to scheduled + real-time + on-demand scans.
Add-MpPreference -ExclusionPath 'D:\a', 'C:\BuildCache', 'C:\Users\runneradmin\AppData\Local\Temp'
Add-MpPreference -ExclusionProcess 'MSBuild.exe', 'cl.exe', 'node.exe', 'dotnet.exe'
Get-MpPreference | Select-Object -ExpandProperty ExclusionPath
```

Gotchas:

- Admin is required. With Tamper Protection enabled, admins can still add exclusions via `Add-MpPreference` or the WMI `MSFT_MpPreference.Add` method, but direct registry edits and disabling real-time protection are blocked. Exclusions are the reliable lever.
- Do not blanket-exclude `C:\` on a machine that matters. Exclude only the workspace, package caches (`~\.nuget\packages`, `%LOCALAPPDATA%\Temp`, `C:\vcpkg`) and trusted toolchain dirs.
- On a managed machine, prefer Group Policy, otherwise a policy refresh or Intune baseline can wipe scripted exclusions:

  `Computer Configuration → Administrative Templates → Windows Components → Microsoft Defender Antivirus → Exclusions → Path Exclusions`

- Exclusions do not bypass everything — ASR rules, network inspection and the filter driver still see file I/O. Bigger wins for raw build speed are a RAM disk or local SSD workspace, excluding the repo from git-status churn, and turning off Windows Search indexing for the build volume.
- Verify what is in effect with `Get-MpComputerStatus` and `Get-MpPreference`; `RealTimeProtectionEnabled` shows whether Defender is actually in play.
