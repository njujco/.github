<p align="center">
  <img src="./banner.svg" width="100%" alt="NJUJ: ivory letterforms on charcoal, circled by a thin tilted ring of light that passes behind the letters"/>
</p>

<p align="center"><b>Offline tools for malware analysis and incident response.</b></p>

## Featured work

Selected projects from NJUJ’s founder, [@njuj](https://github.com/njuj).

### [unmask](https://github.com/njuj/unmask)

<p align="center">
  <a href="https://github.com/njuj/unmask"><img src="./unmask.svg" width="100%" alt="unmask: nested ZIP, loader and resource layers peeled down to an XWorm 5.6 payload, with its C2, key, mutex and Telegram bot read out"/></a>
</p>

Give it a suspicious ZIP or EXE and it follows the delivery chain down to the njRAT or XWorm inside, then decrypts the config: C2 server, keys, mutex, Telegram bot, and where to report each one. It never runs the sample and never contacts the C2.

**[Open unmask →](https://github.com/njuj/unmask)** · Python · MIT

### [ghost-hunter](https://github.com/njuj/ghost-hunter)

<p align="center">
  <a href="https://github.com/njuj/ghost-hunter"><img src="./ghost-hunter.svg" width="100%" alt="ghost-hunter: a process memory map in which one unbacked, executable region with an MZ header and a thread inside is flagged as injected code"/></a>
</p>

Point it at a running Windows machine and it finds code injected into live processes: reflective DLLs, shellcode threads, process hollowing, inline and IAT hooks, module stomping and sleep-masked beacons. Read-only, zero dependencies.

**[Open ghost-hunter →](https://github.com/njuj/ghost-hunter)** · Python · MIT

---

<p align="center"><b><a href="https://github.com/njuj?tab=repositories">Explore all repositories by @njuj →</a></b></p>
