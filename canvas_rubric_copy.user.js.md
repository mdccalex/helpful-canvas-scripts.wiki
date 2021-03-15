### What it does
This script allows you to copy rubrics between courses and accounts. 

### What you do
1. Install Tampermonkey and then click on [canvas_rubric_copy.user.js](https://github.com/mdccalex/helpful-canvas-scripts/raw/main/Tampermonkey%20Userscripts/canvas_rubric_copy.user.js) to add the script
2. Go to a rubric page on your Canvas instance (E.g. https://{your_institution}.instructure.com/accounts/1/rubrics)
3. Click the 'Copy Rubrics' button located on the right-hand sidebar OR click the copy icon on the right side of each rubric on the page and then click the confirmation pop-up to duplicate a rubric in-place
4. Select the rubrics you wish to copy from the list on the left, then select the course or account you wish to copy them to
5. Click the 'Copy' button to start the copy, which should be almost instant and will reload the page once complete

### How it works
This script uses the API endpoints for rubrics to retrieve the details of the selected rubrics along with all criteria/ratings, and then uses the API to feed them back in under the selected context. Although course rubrics are easy as a documented API endpoint exists for them, account rubrics do not have the same documentation yet an identical endpoint exists. 

### The problems it solves
Canvas makes rubric manipulation difficult, and the recommended solutions are not a direct function to copy rubrics. There is no way in the UI to move a rubric to an account. There is also no way of cleanly duplicating a rubric. This tool allows you to carbon copy rubrics at will, currently to any course or account you can access via enrollments and/or admin permissions to sub-accounts or the root account. It now also allows for duplication of rubrics in-place using the copy icon to the right of the rubric names, with a quick confirmation pop-up. 


