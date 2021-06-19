**TL;DL**  
Determine Program Execution / Interactions  

* UserAssist is a method used to populate a user's start menu with frequently used applications.
* Tracks when a GUI application is launched (launched directly from the executable or from a Windows shortcut aka LNK file)
* Everything executed from a command shell will NOT be tracked by UserAssist
* Stored in the Windows Registry (in each users NTUSER.DAT registry file), all values are ROT-13 encoded
* Artifact Location: NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
* Parent: Explorer.exe
* Focus Count (Number of executions)
* Focus Time (Total seconds focused)
* Last Execution Date/Time
* The UserAssist key does not seem to be present on NT4, therefore this functionality was likely introduced in Windows 2000.

Note: The Focus Count and Focus Time are still unreliable.  

![Analyzing-UserAssist-Artifacts](https://github.com/evild3ad/MemProcFS-Analyzer/blob/464c5e4e916005243364ab3d19b2075a4ab573e1/Screenshots/Wiki/UserAssist/Analyzing-UserAssist-Artifacts.png)  
**Fig 1:** Analyzing UserAssist Artifacts w/ RECmd ([EZTools](https://ericzimmerman.github.io/) by Eric Zimmerman)    

![UserAssist-Stats](https://github.com/evild3ad/MemProcFS-Analyzer/blob/d7b55a8a913e508274f6c1be1a5d02f4b0e051ed/Screenshots/Wiki/UserAssist/UserAssist-Stats.png)  
**Fig 2:** UserAssist (Stats)  

![UserAssist-PLugin](https://github.com/evild3ad/MemProcFS-Analyzer/blob/2e1dfeb56bd186f0443ef2ca07a8d9913c016d9f/Screenshots/Wiki/UserAssist/UserAssist-Plugin.png)  
**Fig 3:** UserAssist (Plugin)  


**Last updated: 2021-06-19**  