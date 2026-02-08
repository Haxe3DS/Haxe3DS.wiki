This is where what all the key value stuff are supposed to be doing:
```json
// Using the Default JSON.
{
	"settings": { // Where your settings will be located.
		"linkOptions": { // The linker options after the Application is Compiled
			"ip": "", // IP Address from the 3DS, if it's valid it'll target to the 3DS instead of the Emulator by the link3dsToConsole flag.
			"openEmuIfTransferFailed": false, // Flag if you want to launch using emulator if 3DSLINK failed to launch.
			"link3dsToConsole": true // Flag if you want to actually link to 3DS, logs are printed in the console.
		},
		"libraries": [ // An array of libraries, you should update only if you're removing or adding a library.
			"haxe3ds"
		],
		"defines": [], // Haxe Defines.
		"compileAsCIA": false, // Flag if you want it to Compile as a Working CIA. (requires makerom!)
		"optimizations": { // Optimization flags if you want your compiled build to use less size than before.
			"o2Flag": false, // Flag for O2 optimization, This uses less size but slower compilation. (see https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html#index-O2)
			"gFlag": false // Flag for Debug Strings on .elf file, if you're debugging, set this to false.
		},
		"deleteTempFiles": false // Flag that will delete temporary files if specified. (deletes build.hxml, export dir)
	},
	"metadata": {
		"description": "Made with <3 using Haxe!", // Description on what your App does.
		"title": "Haxe3DS", // Title for your 3DS Application.
		"author": "Author" // The author for your Application.
	}
}
```