This guide will show you on how to install Haxe3DS to start making 3DS Applications!

You will need:
- [Haxe 4.3.2](https://haxe.org/download/version/4.3.2/) (this is the only recommended version of haxe)
- [DevkitPro SDK](https://devkitpro.org/wiki/Getting_Started)
- [Git](https://git-scm.com/downloads)
- [Python 3.12.11](https://www.python.org/downloads/release/python-31211/)

# INSTALLATION:

You will need to install the necessary stuff provided.

### Section I: Installing Haxe 4.3.2.

1. Upon clicking on the haxe 4.3.2 link, download one of the installers.
2. Wait until it's downloaded.
3. When it's done downloading, double click to execute the installer.
4. Complete the installer and close the installer.
5. Upon completing the installer, open up terminal and type `haxe --version`, If you see `4.3.2`, then it's successfully installed.

### Section II: Installing DevkitPro.

1. Upon clicking on the DevkitPro SDK link, Depending on your OS you have to choose the corresponding and complete it there.
2. When successfully installed, check by executing this command: `pacman --version`, if it outputs the version and it's not a bash error or not found then it's successfully installed.

### Section III: Prepping Up.

You successfully installed both DKP and Haxe, Good!

1. Download the template.zip file: https://github.com/NAEL2XD/Haxe3DS/blob/main/template.zip
2. When downloaded, extract the zip file and open to it's directory.
3. Open up CMD and execute this command: `haxelib newrepo`, it should create a haxelib repo for all your haxe libraries.
4. Now execute this command: `haxelib git haxe3ds https://github.com/NAEL2XD/Haxe3DS.git`, it should install the repo for this.
5. Upon installing the haxelib, execute this command: `cp -a ./.haxelib/haxe3ds/git/assets/build.py .`, it will copy the build.py file to this project.
6. Now execute this command `python build.py -g` to create the .json structure, then optionally edit the json to change the behavior for how the project should act.
7. For the moment of truth, execute this command: `python build.py -c`, it should fully compile!
8. If done, it should say "Successfully Compiled" and then launches the 3DSX.