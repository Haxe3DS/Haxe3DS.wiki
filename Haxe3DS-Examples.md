Current Examples that's available.

<details>
  <summary><h2>FileBrowser.hx</h2></summary>

```hx
/**
 * File Manager handling for 3DS's SDMC.
 * 
 * Controls:
 * 		   A - Open File
 * 		   B - Go back to root of directory.
 *   DPAD UP - Decrement Index
 * DPAD Down - Increment Index
 * 		   Y - Close File (only if read)
 * 	   START - Exit
 */
import haxe3ds.util.FSUtil as FS;
import haxe3ds.services.HID;
import haxe3ds.services.APT;
import haxe3ds.Console;
import haxe3ds.services.GFX;

var path:String = "sdmc:/";
var contents:Array<String> = FS.readDirectory(path);
var index:Int = 0;

// This clears the console and fills it with files and dirs.
function printDirectories() {
	index = index >= contents.length ? contents.length-1 : index < 0 ? 0 : index;

	Console.clear();
	for (i in -12+index...12+index) {
		if (i < 0) { // Print nothing and continue
			Sys.println("");
			continue;
		} else if (i >= contents.length) { // Too high of contents
			break;
		}

		Sys.println('${i == index ? "> " : "  "}${contents[i]}${i == index ? " <" : ""}');
	}
}

// Current function that's gonna run.
function main() {
	untyped __include__("3ds.h");
	
    // Initializer.
	GFX.initDefault();
	Console.init(GFX_TOP);
	printDirectories();

    // Main Loop.
	while (APT.mainLoop()) {
		HID.scanInput();
		if (HID.keyPressed(Key.START)) { // Break and exit if user pressed [START]
			break;
		}

		if (HID.keyPressed(Key.DUP)) { // Goes up by -1
			index--;
			printDirectories();
		} else if (HID.keyPressed(Key.DDOWN)) { // Goes down by -1
			index++;
			printDirectories();
		} else if (HID.keyPressed(Key.A)) { // Open File/Dir.
			final f:String = path.substr(6, -1) + contents[index];
			if (!FS.exists(f)) { // It doesn't exist!
				continue;
			}

			if (FS.isFile(f)) { // File
                // Both clear and read the file.
				Console.clear();
				Sys.println(ConsoleColor.borderBlue + FS.readFile(path + f));
				Sys.println(ConsoleColor.borderBlack + "Press Y to quit reading.");

                // Waiter until pressing [Y]
				while (APT.mainLoop()) {
					HID.scanInput();
					if (HID.keyPressed(Key.Y)) break;
				}
			} else { // Directory.
				path += '$f/';
				contents = FS.readDirectory(path);
			}

			printDirectories();
		} else if (HID.keyPressed(Key.B)) { // Back to the root.
			path = "sdmc:/";
			contents = FS.readDirectory(path);
			printDirectories();
		} 
	}

    // Cleanup.
	GFX.exit();
}
```

</details>