# Error message

> [9519:0329/191759.367799:FATAL:setuid_sandbox_host.cc(163)] The SUID sandbox helper binary was found, but is not configured correctly. Rather than run without sandboxing I'm aborting now. You need to make sure that /tmp/.mount_tutanoIe1cLD/chrome-sandbox is owned by root and has mode 4755.

# Solution

[Source](https://github.com/electron/electron/issues/42510#issuecomment-2171583086)

> I found why it is failing, and I also found the solution.
> 
> [2.3.2 AppImage fails to start due to missing sandboxing #2429](https://github.com/arduino/arduino-ide/issues/2429#issuecomment-2099775010)
> 
> As mentioned in the reference documentation, the problem is that Ubuntu 24.04 implemented new restrictions for AppImage apps, which restricts the use of sandboxes.
> 
> The solution is to lift the restrictions that Ubuntu 24.04 implements in the AppImages.
> 
> `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`
> 
> for deactivate restrictions
> 
> `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=1`
> 
> for activate restrictions