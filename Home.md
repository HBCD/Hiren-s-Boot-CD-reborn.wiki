![](https://davescomputertips.com/wp-content/uploads/2015/11/hirens-boot-cd-feature.jpg)

**Hiren's BootCD** is a utility that can be installed on a bootable device, it contains a range of tools that can be very useful, especially when the system does not want to boot.

 Hiren's BootCD contains numerous programs: _antivirus, storage programs, BIOS / CMOS programs, browsers and file managers, cleaning programs, peripheral drivers tools, editors and viewers, file system management tools, hard disk tools , Programs for the MBR (Master Boot Record), MS DOS tools, network tools, optimization programs, partitioning tools, tools for the processor, recovery tools, tools for the registry, tools of remote control, tools of encryption , Boot tools, information system tools, test tools, system tuning tools, and more._

Hirens boot cd stopped updating a few years ago, and this is rebuilding the same hirens with updated programs and improvements, based on version 15.2

---
**Structure disc**

```
.
├── autorun.inf
├── changes.txt
├── HBCD
│   ├── grldr
│   ├── isolinux.cfg
│   ├── menu-custom.lst
│   ├── ...
│   ├── Boot
│   │   ├── chain.c32
│   │   ├── chntpw
│   │   ├── ..;
│   ├── Dos
│   │   ├── Astra.7z
│   │   ├── BiosBoot.7z
│   │   ├── ...
│   ├── Programs
│   │   ├── 3DPChip.cmd
│   │   ├── 7-Zip.cmd
│   │   ├── AcronisDiskDirector.cmd
│   │   ├── ...
│   │   ├── Files
│   │   │   ├── 3DPChip.7z
│   │   │   ├── 7Zip.7z
│   │   │   ├── ...
│   └── XP
│       ├── X
│       ├── XP.BIN
│       ├── ...
├── HBCDMenu.cmd
└── HBCD.txt
```