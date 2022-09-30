## Device fell off domain
In Altiris:
* Remove it from the domain: Right click, Configure, Microsoft Networking, select Workgroup and type WORKGROUP
* Run the join domain and OU jobs on it
* Right click, Execute `gpupdate /force`

## Device won't boot to thumbdrive
* Plug in thumbdrive
* Open bios settings
* Boot sequence
* Add a boot option
* Give it a name
* Hit ... to pick a file
* Find device in the dropdown with folder EFI, probably FS0:
* Pick /EFI/Boot/bootx64.efi
* Save and exit