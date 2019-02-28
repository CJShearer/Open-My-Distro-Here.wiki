# How does this work?
The process was more complicated than it should be, but there were many obstacles to overcome. I wanted to do this entirely from in the registry, without any outside scripting, so I was limited me to launching one program. In my first attempt, I added `ubuntu1804.exe` to the `HKEY_CLASSES_ROOT\Directory\Background\shell\WSL\command` registry key and ran it from the my desktop.

![](https://github.com/CJShearer/Open-Ubuntu-Shell-Here/blob/assets/attempt1.png)

Okay, so I needed to figure out how to launch from the working directory. This would have been much easier was I able to provide a launch directory for Ubuntu as an argument, but alas, that was not an option. However, I found that supplying /bin/bash as a command to be run would load the working directory for some reason: `ubuntu1804.exe run /bin/bash/`

![](https://github.com/CJShearer/Open-Ubuntu-Shell-Here/blob/assets/attempt2.png)

Huh, it loaded system32. After some research, it turned out that system32 is [the default working directory if none is specified](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.workingdirectory?view=netframework-4.7.2#remarks). So, when a process is loaded from the registry, it does not have a working directory loaded in `%CD%`. How, then, does any other "open-shell-here" know what folder to use?

Enter [dynamic shell variables](https://superuser.com/questions/136838/which-special-variables-are-available-when-writing-a-shell-command-for-a-context) - a seemingly undocumented windows version of [prompt expansion](http://zsh.sourceforge.net/Doc/Release/Prompt-Expansion.html) for programs launched from registry. With access to the variable for a program's launch directory, `%W`, I needed to set `%CD%` to `%W`. The easiest way to do that was to launch powershell, set its location, then start Ubuntu with the `run /bin/bash` option.
```
powershell.exe -command "Set-Location -literalPath '%V'; Start-Process ubuntu1804.exe -ArgumentList 'run /bin/bash'"
```
![](https://github.com/CJShearer/Open-Ubuntu-Shell-Here/blob/assets/attempt3.png)

It worked, but chaining program launches is hacky, and I wanted to do this with a single launch. I realized at this point I could change the directory before running /bin/bash with `cd '%W' && /bin/bash/`. However, this introduced a new problem. As file paths are different on Windows and Linux, specifically at the root, where “C:/” becomes “/mnt/c”, I had to convert the path myself. Thankfully, wsl has a built in path converter, [wslpath](https://docs.microsoft.com/en-us/windows/wsl/release-notes#build-17046). Bringing it all together, I converted the path from `%W` with wslpath, set that as the working directory with `cd`, then ran `/bin/bash/`: 
```
ubuntu1804.exe run "cd `wslpath '%W'` && /bin/bash"
``` 

![](https://github.com/CJShearer/Open-Ubuntu-Shell-Here/blob/assets/attempt4.png)

Fantastic! Now to deal with an edge case - spaces in the directory path. What I need is for quotations to appear around the path, but only when consumed by Ubuntu. To ensure the quotations are consumed by Ubuntu, and not another process along this chain of command calls, I will have to use some careful character escaping. The first thing I did was change the [command substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html) method for the wslpath command from back-ticks to $(...). This was an aesthetic choice for my own sanity, as it easier to read. Next, I added escaped quotes around the command substitution, resulting in the following:
```
ubuntu1804.exe run "cd \"$(wslpath '%W')\" && /bin/bash"
```

That should do it! Now to escape it so a regedit script sees it as a string:
```
@="ubuntu1804.exe run \"cd \\\"$(wslpath '%W')\\\" && /bin/bash\""
```
ಠ_ಠ