*[[<- back | https://github.com/alefebre/Champlain-Tech-Journal/wiki/ITS-192%3A-Range-Ops-Internship]]*

### Steps:
1. Downloaded the files
2. Opened Proxmox, selected devops-nitrogen, and selected the 'local' storage.
3. Uploaded the 2 files with the prefix 'al-' to tell them apart more easily.
4. Clicked 'Create VM'
5. Assigned the VM ID '1999', named it 'LeFebreWin2019', and assigned it to the 'Interns' resource pool.
6. Under the OS tab, assigned the storage to 'local', and the ISO image to the 'Server Eval' image. Assigned the type to 'Microsoft Windows' and the version to '10/2016/2019'. Then ticked to add an additional drive, assigned the storage to 'local', and the ISO image to the 'virtio-win' image.
7. Didn't change anything under the systems tab.
8. Confirmed the Disks and CPU tabs had the correct configuration.
9. Under the Memory tab, set the allocated RAM to 4096MiB.
10. Under the Network tab, set the bridge to 'lefebrenet' and confirmed the model was set to 'Intel E1000'.
11. Confirmed the settings and powered on the VM.
12. Followed the Windows installation process and installed Windows.
13. Set the administrator password to Ch@mpl@1n!25.
14. Logged into the admin account and opened file explorer.
15. Navigated to "This PC" and the "virtio-win" drive.
16. Opened the "virtio-win-gt-x64" installer.
17. Selected the 'vioscsi' option and installed it.