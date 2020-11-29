### What it does
This script allows you to get the distribution of grades for all active students in a course in Canvas by scrolling the gradebook. 

### Instructions
1. Go to a gradebook page for a course in Canvas
2. Scroll the page down to where the added "Check Grade Distribution" button is.
3. Scroll the gradebook table horizontally until the 'Total' column is visible.
4. Click the button
5. At a reasonable pace, scroll the gradebook table vertically until you have passed all of the grades. The script is scanning once per second.
6. Once complete (progress is shown as the text of the button), a basic javascript popup appears at the top of the page showing the count for each grade, and the button is hidden from view until the page is reloaded. 

### How it works
This script uses the [/api/v1/courses/{course_id}/users](https://canvas.instructure.com/doc/api/courses.html#method.courses.users) endpoint to get a list of active student IDs for the course. It then scans the visible cells of the gradebook every second for grades in the totals column that it hasn't already using the list of student IDs. The user must scroll the gradebook vertically to cover the entirety of the totals column. When it counts a grade, it removes the student ID from the list so that that grade cannot be counted again. It repeats this process until there are no student IDs left. When there are no student IDs left, a popup appears showing the count for each grade. 

### Known issues
* Sometimes when you click the "Check Grade Distribution" button, nothing happens even though you can see the totals column. This happens occasionally, just refresh the page and try it again and it usually works as expected. 
* The grades are hardcoded. A more universal solution is needed.
* No support for gradebook filters at this stage. If the filters are in any way removing students from the gradebook, the script will not complete. Possible solutions might include adding a live count visible to the user so that a complete count is not necessary.


