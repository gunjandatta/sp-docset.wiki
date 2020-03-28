### [[Previous Step|Step 4]]

## Custom Intellisense

### Code Overview

* Methods
     * getItemId()
          * Gets the "ID" query string value
          * If the ID is not found, the "RootFolder" url can be used to get the item id information
          * This occurs when the document set item contains sub-folders
     * getItemInfo()
          * Loads the item list form information for the document set
          * We will specify the default Title and DocumentSetDescription fields to display in the list form

### [ds.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/docset/ds.ts)

```ts
import { ContextInfo, Helper, List, SPTypes } from "gd-sprest-bs";

/** List Name */
export const ListName = "Doc Set Demo";

/**
 * Configuration
 */
export const Configuration = Helper.SPConfig({
    ListCfg: [
        {
            ListInformation: {
                Title: ListName,
                BaseTemplate: SPTypes.ListTemplateType.DocumentLibrary,
                ContentTypesEnabled: true
            },
            ContentTypes: [
                {
                    Name: "Dashboard Item",
                    Description: "Displayed in the ribbon new item text.",
                    ParentName: "Document Set",
                    onCreated: () => {
                        // Get the list document set home page
                        List(ListName).RootFolder().Folders("Forms").Folders("Document Set").Files("docsethomepage.aspx").execute(page => {
                            // Add the dashboard webpart
                            Helper.addScriptEditorWebPart(page.ServerRelativeUrl, {
                                title: "Dashboard",
                                description: "Displays the custom dashboard.",
                                chromeType: "None",
                                index: 0,
                                zone: "WebPartZone_Top",
                                content: '<div id="dashboard"></div>'
                            });

                            // Add the reference to the library and initialize script
                            // Add the dashboard webpart
                            Helper.addScriptEditorWebPart(page.ServerRelativeUrl, {
                                title: "Library Reference",
                                description: "Loads the dashboard library and initializes the solution.",
                                chromeType: "None",
                                index: 0,
                                zone: "WebPartZone_Bottom",
                                content: [
                                    '<script type="text/javascript" src="' + ContextInfo.webServerRelativeUrl + '/siteassets/sp-docset.js"></script>',
                                    '<script type="text/javascript">',
                                    '// Wait for the library to be loaded',
                                    'SP.SOD.executeOrDelayUntilScriptLoaded(function() {',
                                    '\t// Render the dashboard',
                                    '\tDocSetDemo.Dashboard(document.querySelector("#dashboard"));',
                                    '}, "docset-demo");',
                                    '</script>'
                                ].join('\n')
                            });
                        });
                    }
                }
            ]
        }
    ]
});
```

### [[Next Step|Step 6]]