### What it does
This script allows you to copy rubrics between courses and accounts. 

### What you do
1. Go to a rubric page on your Canvas instance
2. Click the 'Copy Rubrics' button located on the right-hand sidebar
3. Select the rubrics you wish to copy from the list on the left, then select the course or account you wish to copy them to
4. Click the 'Copy' button to start the copy

### How it works
This script uses the API endpoints for rubrics to retrieve the details of the selected rubrics along with all criteria/ratings, and then uses the API to feed them back in under the selected context. Although course rubrics are easy as a documented API endpoint exists for them, account rubrics do not have the same documentation yet an identical endpoint exists. 

### The problems it solves
Canvas makes rubric manipulation difficult, and the recommended solutions are not a direct function to copy rubrics. There is no way in the UI to move a rubric to an account. There is also no way of cleanly duplicating a rubric. This tool allows you to carbon copy rubrics at will, currently to any course or account you are directly related to through enrolments or admin membership. 

### Known issues
* Lacks ability for admins of accounts to see all courses under those accounts. This is a planned improvement.


