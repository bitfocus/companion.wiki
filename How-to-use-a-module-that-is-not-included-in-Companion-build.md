When a module for a connection is ready and got accepted by the maintainers it usually will be included in the Companion build and you download it together with Companion and can use it right away.  
Sometimes you may want to run a connection where the code is not included (yet). Maybe the developer is still working at it and you want to test the connection in an early stage or it is a custom module not meant for public distribution.  
Since Companion 3.0 you can use your own connection code without the need for a full development environment. Here is how you do it.
## Get the developer module
You will be provided with a developer module by mail or by download.
A developer module is a folder with some code files and maybe subfolders in it. At any case there will be a subfolder with the name `companion` and within that subfolder a file named `manifest.json`. The module folder is the parent folder of the folder named companion. You may get it uncompressed as a bunch of files or in a compressed/archived version. The archive usually has a TAR-GnuZip format with the file extension `.tgz` and usually, but not necesarrily the filename `pkg.tgz`.  
If you have a different archive format like zip or 7z, the developer may have compressed the package again. You have to uncompress it until you are left with either some .tgz or with the uncompressed module folder.  

## Windows / Macos / Linux GUI
- Put the whole folder containing the developer module code or the packed version of that module in any folder on your computer. This folder should be empty or only contain developer modules.
- If you want to use packaged modules, create an empty file in that folder with the name `DEBUG-PACKAGED` and no file extension.
- Open/show the launcher window of Companion.
![](https://digitaldrummerj.me/images/companion/companion-cog.png)  
- In the top right corner you will see a Cog. Click on it to show the settings for the developer modules.
- Click on "Select" to select the directory where you have stored your developer modules.
- Click on "Launch GUI" to open the Admin interface. In the connections list you should find the connection provided by the developer module. If the developer module is using the same internal ID as a module that is distributed with Companion, it will override the distributed version.  
If you don't see the developers module, please check the log and switch on debug, maybe the module has crashed.
- You can replace a developers module or parts of it on the harddrive while Companion is running. Companion will detect the change and restart only that module without affecting other modules. 

## RaspberryPI / Headless Linux
- Find the developers module folder on your installation. First go to the folder where Companion is installed, it is a subfolder of the Companion directory with the name `module-local-dev`.
- Put the whole folder containing the developer module code or the packed version of that module in that `module-local-dev` folder. 
- If you want to use packaged modules, create an empty file in that folder with the name `DEBUG-PACKAGED` and no file extension.
- Run Companion.
- Open the Admin interface in your Browser. In the connections list you should find the connection provided by the developer module. If the developer module is using the same internal ID as a module that is distributed with Companion, it will override the distributed version.  
If you don't see the developers module, please check the log and switch on debug, maybe the module has crashed.
- You can replace a developers module or parts of it on the harddrive while Companion is running. Companion will detect the change and restart only that module without affecting other modules.