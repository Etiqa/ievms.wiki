1. Control ISO is downloaded, by default, from _development_ branch instead of _master_
2. Disabling Edge's first run wizard is not working
3. Add support for command line switches to choose Firefox ESR version
4. Add support for running a single phase after a VM has been created
5. Deploy and run Selenium node (run at logon or startup)
6. Clean up installation files on guest
7. Sometimes task.bat file is not transferred on the guest and the script waits forever for the VM to shutdown: before invoking schtasks, ensure [the right] task.bat is present