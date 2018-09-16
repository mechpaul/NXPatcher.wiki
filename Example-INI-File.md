```
[fileassociations]  
patch = read  
exe = split  
wz = version  

[read]  
ifusefastpatch = 1  
outputfolder = Patcher  
ifbackup = 0  
backupdir = v{nxpatcher:version}  
ifdeltxt = 1  
deltxt = {nxpatcher:inputfileprefix}.txt  
ifautoapply = 1  

[hijack]  
ifusefastpatch = {read:ifusefastpatch}  
outputfolder = {read:outputfolder}  
ifbackup = {read:ifbackupfiles}  
backupdir = {read:backupdir}  
ifdeltxt = {read:ifdeltxt}  
deltxt = {read:deltxt}  
ifautoapply = {read:ifautoapply}  

[split]  
ifoutputbase = 0  
outputbase = output/{nxpatcher:inputfileprefix}.base  
ifoutputnotice = 0  
outputnotice = output/{nxpatcher:inputfileprefix}.txt  
ifoutputpatch = 1  
outputpatch = output/{nxpatcher:inputfileprefix}.patch  

[write]  
ifinputbase = 0  
inputbase = ManualPatchUnpack.base  
ifinputnotice = 0  
inputnotice = ManualPatch.txt  
outputexe = output/{nxpatcher:inputfileprefix}.exe  
ifautorun = 1  

[version]  
ifallwzfiles = 1  
```