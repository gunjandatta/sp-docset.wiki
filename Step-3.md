### [[Previous Step|Step 2]]

# Code Solution

Now that we have created and configured the project, it's time for the fun stuff...the code.

## Code Example

This code example will create a dashboard for the document set homepage. This dashboard is designed to display minimal information, so it can be built upon based on client requirements.

### Source Code

- [[src/cfg.ts|Step 4]] - Define the SharePoint assets.
- [[src/ds.ts|Step 5]] - Define the methods to get the dashboard list item information.
- [[src/dashboard.ts|Step 6]] - The dashboard to render on the document set homepage.
- [[src/index.ts|Step 7]] - This is the main entry point for the source code. It will generate the global variables and initialize the solution.

### Next Steps

This is just a code example, so I kept a lot of code within the various form code files. I encourage you to update this solution and further customize it for your client requirements. Below are some examples of what I recommend you do first.

#### Custom Styling

Add custom css/sass styling for the list item form.

#### Custom Process

Create a choice field to defining the various statues of a process. Create tabs for each status, defined by the choice field. Display the dashboard for each status, and create a new "Next Step" button to move to the next step in the process.

### [[Next Step|Step 4]]