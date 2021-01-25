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
import { Helper, ContextInfo, Web } from "gd-sprest-bs";

/**
 * Data Source
 */
export const DataSource = {
    /**
     * Gets the item id from the query string value "ID"
     */
    getItemId: (): PromiseLike<number> => {
        // Return a promise
        return new Promise((resolve, reject) => {
            let folderUrl = null;

            // Get the item id from the querystring
            let qs = document.location.search.split('?');
            qs = qs.length > 0 ? qs[1].split('&') : [];
            for (let i = 0; i < qs.length; i++) {
                let qsItem = qs[i].split('=');
                let key = qsItem[0];
                let value = qsItem[1];

                // See if this is the "id" key
                if (key == "ID") {
                    // Resolve the promise
                    resolve(parseInt(value));
                    return;
                }
                // Else, see if this is the root folder url
                else if (key == "RootFolder") {
                    // Decode the folder url
                    folderUrl = decodeURIComponent(value);

                    // Get the root folder of the document set
                    let rootFolder = folderUrl.replace(ContextInfo.listUrl + "/", "").split('/')[0];

                    // Set the root folder url
                    folderUrl = [ContextInfo.listUrl, rootFolder].join('/');
                }
            }

            // See if the folder url exists
            if (folderUrl) {
                // Get the folder's associate list item
                Web().getFolderByServerRelativeUrl().ListItemAllFields().execute(item => {
                    // Resolve the promise
                    resolve(item.Id);
                }, reject);
            }

            // Reject the promise
            reject("Unable to find item information in querystring.");
        });
    },

    /**
     * Gets the item information
     */
    getItemInfo: (): PromiseLike<Helper.IListFormResult> => {
        // Return a promise
        return new Promise((resolve, reject) => {
            // Get the item id
            DataSource.getItemId().then(itemId => {
                // Get the item information
                Helper.ListForm.create({
                    listName: ContextInfo.listTitle,
                    itemId,
                    fields: ["Title", "DocumentSetDescription"]
                }).then(resolve, reject);
            }, reject);
        });
    }
}
```

### [[Next Step|Step 6]]