This is where what all of the key value stuff are suppose to be doing:
```json
{
    "settings": { // This is where all of your based settings are used.
        "deleteTempFiles": true, // Upon every compilation if it should delete the temporary files. (For most compiler fixes, default is true)
        "makeAs": "3dsx", // This is where you can link your built application, Available: 3DSX, CIA
        "libraries": ["haxe3ds"], // All your libraries that you wanna include here, needed for... build.hxml
        "3dslink": { // For linking your built applications to your hardware 3DS
            "ip": "0.0.0.0", // The IP Address of your 3DS, can be found in Homebrew Launcher > [Y] > IP Addr
            "debugMode": false // Whenever if it should also display traced text in the console (will enable server!)
        }
    },
    "metadata": { // The current information for this app
        "title": "Haxe3DS", // Title that will be set
        "description": "Made with <3 using Haxe!", // Description for infos like "App that sets play coins"
        "author": "Author" // Current author made by yourself <3
    }
}
```