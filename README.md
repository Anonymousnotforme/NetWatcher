# NetWatch

See which programs on your computer are talking to the network, in a 1996-style window written in C++ with the plain Win32 API.

## Features

- TCP connections, listening ports and UDP sockets
- IPv4 and IPv6
- Process name and PID for each entry
- Refreshes every second, with **Pause**
- Click a column header to sort
- Double-click a connection to look up its remote address in IPSearcher
- Classic Windows controls, no third-party libraries

## Build

Requirements: Visual Studio 2026 with the **Desktop development with C++** workload and a Windows 10/11 SDK.

1. Open `NetWatch.sln`.
2. Select `Release | x64`.
3. Build Solution (`Ctrl+Shift+B`).

Output: `bin\x64\Release\NetWatch.exe`

## Usage

| Action | How |
|---|---|
| Hide listening and UDP ports | Untick **Show listening and UDP ports** |
| Freeze the list | Tick **Pause** |
| Look up a remote address | Double-click the row, or select it and press `Enter` |

For lookups, place `IPSearcher.exe` in the same folder as `NetWatch.exe`. IPSearcher sends public addresses to `ipwho.is` and `rdap.org`.

## Limitations

- It shows connections, not their contents or traffic volume.
- Connections that open and close between two refreshes can be missed.
- UDP entries show the local port only, with no remote address.
- It reads this computer only.
