Current Examples that's available.

<details>
  <summary><h2>Terminate Example</h2></summary>

```hx
import haxe3ds.Console;
import haxe3ds.services.APT;
import haxe3ds.services.GFX;
import haxe3ds.services.HID;
import haxe3ds.services.NS;
import haxe3ds.util.Env;

function main() {
	GFX.initDefault();
	NS.init();
	Console.init(GFX_TOP);

	Sys.println("Haxe3DS Terminate Title Test");
	Sys.println("A     - Calls NS.terminate()");
	Sys.println('Start - Exits ${Env.is3DSX ? "3DSX" : "Application"}');

	while (APT.mainLoop()) {
		HID.scanInput();
		if (HID.keyPressed(Key.A)) {
			NS.terminate();
		}

		if (HID.keyPressed(Key.START)) {
			break;
		}
	}

	NS.exit();
	GFX.exit();
}
```

</details>