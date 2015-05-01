1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag.
1. Use gradle to clean the project.
1. Build project and run tests with gradle.
1. Use gradle to clean the project.
1. Run tests again.
1. Run `OPTIONS` command directly from the console (not from inside the application). Ensure the application ends after showing the available commands.
1. List courses directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Create two students.
1. Create two teachers.
1. Try to create a student with an existing student number.
1. Try to create a student with an empty number.
1. Try to create a student with a number containing letters.
1. List all users, for each one of the following formats: 
	* `text/plain` - output directly to the console.
	* `text/html` - output to a file.
	* `application/json` - output to a file.
1. Get information about a specific teacher, using the `text/html` format and a file output.
1. Try to get information about a teacher that doesn't exists, using the `text/html` format and a file output.
1. Create the "LS" Course 
1. Create the "1415v-D1" class on the "LS" course.
1. Add a new teacher to the previous class.
1. Add two students to the previous class.
1. Create the "1415v-N1" class on the previous course.
1. Create new groups without students on "1415v-D1" and "1415v-N1". Ensure both groups have the number 1. 
1. Create new groups with two students each on "1415v-D1" and "1415v-N1". Ensure both groups have the number 2.
1. Create a new group with on "1415v-D1" using the *same* students used on the previous command. 
1. List the groups of both classes, using the `text/html` format and the a file output.
1. Remove the first student from group 2 on "1415v-D1".
1. List the groups of both classes, using the `text/html` format and the a file output.
1. Change the name of a student in a group.
1. List the groups of both classes, using the `text/html` format and the a file output.
1. Exit the application.