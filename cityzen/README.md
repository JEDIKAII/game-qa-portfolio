# CityZen Playtest — Game exits on launch without an error message

[Portfolio](../README.md) · [Test environment](../README.md#test-environment) · [Error log and screenshot](#directx-11-evidence)

**Severity** — Blocker. I could not reach the main menu on the tested laptop.  
**Status** — Submitted through the developer’s support form.  
**Platform** — Steam on Windows, Unreal Engine 5, `NeonClient-Win64-Shipping.exe`.

## Steps to reproduce

1. Install CityZen Playtest through Steam.
2. Verify the integrity of the game files. Steam reported that all files were valid on my system.
3. Leave the launch options empty and click **Play**.
4. Watch the Steam button and check whether an error dialog appears.

**Expected result** — The game reaches the main menu or displays a message explaining why it cannot start.

**Actual result** — Steam shows *Running* for about two seconds, then returns to *Play*. No error dialog appears.

## Follow-up test

I added `-dx11` to the Steam launch options and clicked **Play** again. This time, the game displayed a `LowLevelFatalError` stating that the build was not configured for D3D11.

The error explains why the DirectX 11 attempt failed. The cause of the silent exit with default settings remains unknown.

## DirectX 11 evidence

```text
LowLevelFatalError [File:D:\build\++UE5\Sync\Engine\Source\Runtime\RHI\Private\Windows\WindowsDynamicRHI.cpp] [Line: 1180] 
Unable to launch with RHI 'D3D11' since the project is not configured to support it.
0x00007ff79d29d4a2 NeonClient-Win64-Shipping.exe!UnknownFunction []
0x00007ff79d2a0e42 NeonClient-Win64-Shipping.exe!UnknownFunction []
0x00007ff79d29f76c NeonClient-Win64-Shipping.exe!UnknownFunction []
```

![CityZen Playtest fatal error when launched with the -dx11 option](https://github.com/user-attachments/assets/c1726d0e-0182-4b77-a726-6ff1ad246135)
