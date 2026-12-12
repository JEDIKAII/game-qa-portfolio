# Game QA & Bug Hunting Portfolio — NullRecast

Independent Game Tester specializing in gameplay mechanics, edge-case breaking, compatibility testing on mid-range hardware, and technical bug documentation.

[CityZen Playtest](#bug-reports) · [Iron Nest Demo](iron-nest/README.md) · [Video evidence](https://youtu.be/c04DSVrqO_Q)

---

## Test Environment (Primary Setup)
* **Device:** Lenovo Laptop
* **OS:** Windows 10/11
* **Processor (CPU):** Intel Core i3-1005G1 @ 1.20GHz
* **Memory (RAM):** 8 GB DDR4 (3200 MT/s)
* **Graphics (GPU):** Intel UHD Graphics
* **Storage:** NVMe SSD 512 GB

## Bug Reports

### 1. [Blocker / Crash] CityZen Playtest — Silent Crash on Launch & Missing D3D11 Support
* **Game:** CityZen Playtest (Steam)
* **Engine:** Unreal Engine 5 (`NeonClient-Win64-Shipping.exe`)
* **Severity:** Blocker (Game unplayable)
* **Status:** Submitted via official developer support form
* **Environment:** Lenovo Laptop, Windows 10/11, Integrated/Mid-range Laptop GPU

**Summary:**  
The Playtest build silently crashes ~2 seconds after clicking "Play" in Steam without displaying an error window. Attempting to force DirectX 11 via `-dx11` launch option triggers a fatal RHI error, confirming that DX11 support is disabled in the UE5 build settings and preventing launch on mid-range/older laptop GPUs.

**Steps to Reproduce:**
1. Install `CityZen Playtest` via Steam.
2. Verify integrity of game files (all files valid).
3. Click **Play** -> Status changes to *Running* for ~2 seconds and silently reverts to *Play*.
4. Add `-dx11` to Steam Launch Options and click **Play** -> `LowLevelFatalError` window appears.

**Expected Result:**  
The game launches normally (or falls back to DirectX 11 / displays a clear GPU compatibility warning).

**Actual Result:**  
Silent crash on default launch; `LowLevelFatalError` when forcing D3D11.

**Crash Log / Stack Trace:**
```text
LowLevelFatalError [File:D:\build\++UE5\Sync\Engine\Source\Runtime\RHI\Private\Windows\WindowsDynamicRHI.cpp] [Line: 1180] 
Unable to launch with RHI 'D3D11' since the project is not configured to support it.
0x00007ff79d29d4a2 NeonClient-Win64-Shipping.exe!UnknownFunction []
0x00007ff79d2a0e42 NeonClient-Win64-Shipping.exe!UnknownFunction []
0x00007ff79d29f76c NeonClient-Win64-Shipping.exe!UnknownFunction []
```

<img width="1920" height="1029" alt="Bag1" src="https://github.com/user-attachments/assets/c1726d0e-0182-4b77-a726-6ff1ad246135" />

### 2. [Gameplay / Localization] Iron Nest Demo — Collision and Russian UI

I tested where the player can move inside the game environment and reviewed Russian text in menus, interactive objects and mission messages. The [03:41 recording](https://youtu.be/c04DSVrqO_Q) documents 20 examples. Seven localization reports pair the original text with a screenshot and a proposed correction.

- [Case study and test setup](iron-nest/README.md)
- [Gameplay reports and 20 timestamped clips](iron-nest/gameplay.md)
- [Russian localization review](iron-nest/localization.md)
