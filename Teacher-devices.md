## When a device falls off the domain
In Altiris:
* Remove it from the domain: Right click, Configure, Microsoft Networking, select Workgroup and type WORKGROUP
* Run the join domain and OU jobs on it
* Right click, Execute `gpupdate /force`
