### What it does
This script allows you to analyse rubric or rubric rating use in a course. 

### What you do
1. Install Tampermonkey and then click on [canvas_rubric_analysis.user.js](https://github.com/mdccalex/helpful-canvas-scripts/raw/main/Tampermonkey%20Userscripts/canvas_rubric_analysis.user.js) to add the script
2. Go to a rubric page on your Canvas instance (E.g. https://{your_institution}.instructure.com/courses/1/rubrics)
3. Click the 'Analyse Rubrics' button located on the right-hand sidebar of a rubric list page OR the "Analyse Rubric" button located on the right-hand sidebar of a rubric page

### How it works
This script uses the API endpoints for assignments and submissions to add details of how many assignments in a course a rubric is used in, or how many submissions a rubric rating is used in.

### The problems it solves
Canvas lacks the ability to analyse how much a rubric and its ratings are used within a course. This tool allows you to quickly do so to establish whether a rubric is even used within a course (a problem when rubrics are copied over from course to course, year after year), and to see how much each rating of a rubric is used within a course amongst graded student submissions. 


