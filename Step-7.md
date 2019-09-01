### [[Previous Step|Step 6]]

## Main Source File

#### Global Variable

The global variable will be created for the script editor webparts that are on the document set homepage. We will be utilizing the SharePoint script-on-demand (SOD) library to notify the scripts that the library has been loaded. This will notify the script editor webpart that the library has been loaded, and to run the dashboard initialization method.

### [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-docset/master/src/index.ts)

```ts
import { Helper } from "gd-sprest-bs";
import { Configuration } from "./cfg";
import { Dashboard } from "./dashboard";
import "./styles.scss";

/**
 * Global Variable
 */
window["DocSetDemo"] = {
    Configuration,
    Dashboard
}

// Notify SharePoint that this library is loaded
Helper.SP.SOD.notifyScriptLoadedAndExecuteWaitingJobs("docset-demo");
```

### [[Next Step|Step 8]]