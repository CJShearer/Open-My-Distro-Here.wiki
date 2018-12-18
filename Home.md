# How does this work?
The process was more complicated than it should be, but there were many obstacles to overcome. I wanted to do this entirely from in the registry, without any outside scripting, so I was limited me to launching one program. In my first attempt, I added `ubuntu1804.exe` to the `HKEY_CLASSES_ROOT\Directory\Background\shell\WSL\command` registry key and ran it from the my desktop.

![](https://github.com/CJShearer/Open-Ubuntu-Shell-Here/blob/assets/attempt1.png)

Okay, so I needed to figure out how to launch from the working directory. This would have been much easier was I able to provide a launch directory for ubuntu as an argument, but alas, that was not an option. However, I found that supplying /bin/bash as a command to be run would load the working directory for some reason: `ubuntu1804.exe run /bin/bash/`

![](https://github.com/CJShearer/Open-Ubuntu-Shell-Here/blob/assets/attempt2.png)

Huh, it loaded system32. After some research, it turned out that system32 is [the default working directory if none is specified](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.workingdirectory?view=netframework-4.7.2#remarks). So, when a process is loaded from the registry, it does not have a working directory loaded in `%CD%`. How, then, does any other "open-shell-here" know what folder to use?

Enter [dynamic shell variables](https://superuser.com/questions/136838/which-special-variables-are-available-when-writing-a-shell-command-for-a-context) - a seemingly undocumented windows version of [prompt expansion](http://zsh.sourceforge.net/Doc/Release/Prompt-Expansion.html) for programs launched from registry. With access to `%V`, the variable for a program's launch directory, I now needed to set `%CD%` to `%V`. No problem, I'll just launch powershell, set it's location, then start ubuntu with the `run /bin/bash` option.
```
powershell.exe -command "Set-Location -literalPath '%V'; Start-Process ubuntu1804.exe -ArgumentList 'run /bin/bash'"
```
![](https://github.com/CJShearer/Open-Ubuntu-Shell-Here/blob/assets/attempt3.png)

Okay, that works...but it's really hacky. When opening a linux shell, the last thing I want to see is PS, even if just for a moment.
 


. I launched PowerShell at the working directory, then launched an ubuntu process from there.
  To begin with, file paths between Windows and Linux are different, specifically at the root, where “C:/” becomes “/mnt/c”. Furthermore, my WSL distro (Ubuntu 18.04) does not have a command line argument for launching from a given directory, so even if it did, I would still need to convert the path. The final issue was the limit of what you can do with a single shell command. wanted to do this without a  
