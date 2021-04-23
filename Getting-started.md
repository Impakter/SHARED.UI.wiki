## Step 1 - Creating/Updating Components

Clon SHARED.UI project. Create a new component or update the existing component in the appropriate folder in /components folder.
Add the component on index.js file in /components folder if new component is created.
Push the changes to master branch


## Step 2 - Adding/Updating Component library
**If it’s a New Project:**
From the project where you want to use he Shared UI components, go to CLI and use 
`git add url —-save` to add the SHARED.UI project.

**If the SHARED.UI is already added** 
You can confirm this by checking package.json file which should contain “uicomponents” in the list of dependencies.
Use `npm update` from CLI to fetch the latest changes from SHARED.UI library.



## Step 3 - Using Components
Use `import { ComponentName } from “uicomponents”` inside the component where you want to use SHARED.UI components
