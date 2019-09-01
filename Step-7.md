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

#### Custom Styling

The SASS file _(src/styles.scss)_ referenced by the main source file will hide the top-left webpart zone, displaying an image by default for the document set homepage. Use this file to add other custom styling for the dashboard.

### [styles.scss](https://raw.githubusercontent.com/gunjandatta/sp-docset/master/src/styles.scss)

```scss
/*
    SharePoint Online (You will have to adjust for SharePoint On-Premise Environments)
    Target the top left webpart zone and hide it
    Adjust the margins to give the right webpart zone the full width
*/
#DeltaPlaceHolderMain > table:first-child > tbody > tr > td:first-child {
    display: none;
}
```

### [[Next Step|Step 8]]