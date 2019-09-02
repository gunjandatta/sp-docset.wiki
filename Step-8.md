### [[Previous Step|Step 7]]

## Demo

### Configuration

#### Reference TypeScript

Run ```npm link typescript``` to link this solution to the version of typescript installed w/ NodeJS. You only need to run this once.

#### Build the solution

Run ```npm run build``` to create the ```dist/sp-docset.js``` bundled JavaScript file.

#### Upload SharePoint Assets

Access your SharePoint site and upload the ```dist/sp-docset.js``` file to the ```Site Assets``` library root folder.

#### Install the Solution

Ensure you are view a "Classic Page". There is a link in the bottom left which will allow you to view the page in classic mode. Press (F-12 or Ctrl+Shift+I) to access the developer tools. Type in the following to load the library, to make the ```DocSetDemo``` global variable available.

```js
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/sp-docset.js"; document.head.appendChild(s);
```

#### Create the Document Set

```js
DocSetDemo.Configuration.install()
```

![Install Solution](https://github.com/gunjandatta/sp-docset/blob/master/images/demo-install.png)

#### Library Updates

The solution will add the script editor webparts to the document set homepage, but you will need to access it manually and remove the default list form webparts from the page. Access the page at ```[list url]\forms\document set\docsethomepage.aspx```.

### Test

Make sure you are viewing the "Classic Page". There is a link in the bottom left to revert to it. In a real-world solution, you will need to set the list settings to ensure the "Classic Experience" is selected.

#### Create New Item

Create a test document set item

![Update List Forms](https://github.com/gunjandatta/sp-docset/blob/master/images/demo-create-item.png)

#### View Session Information

After adding the item, it will redirect you to the display form.

![View Session Information](https://github.com/gunjandatta/sp-docset/blob/master/images/demo-view-dashboard.png)

#### View Display/Edit Forms

From the display form, click on the "Edit" button and proceed to make an update. Validate the change after updating the form.

![View Form](https://github.com/gunjandatta/sp-docset/blob/master/images/demo-view-form.png)

![Edit Form](https://github.com/gunjandatta/sp-docset/blob/master/images/demo-edit-form.png)

#### Uninstall Solution

To uninstall the solution, access the document set homepage and run the uninstall command from the browser console.

```js
DocSetDemo.Configuration.uninstall()
```

### Next Steps

This is just a code example, so I kept a lot of code within the various form code files. I encourage you to update this solution and further customize it for your client requirements. Below are some examples of what I recommend you do first.

#### Custom Styling

Add custom css/sass styling for the list item form.

#### Custom Process

Create a choice field to defining the various statues of a process. Create tabs for each status, defined by the choice field. Display the dashboard for each status, and create a new "Next Step" button to move to the next step in the process.
