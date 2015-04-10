## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new optional component, called _headers_, placed after the path and before the parameters

~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:plain/text|accept-language:en-gb
~~~

### Multiple visualization formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `plain/text`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML). Example: [http://jsfiddle.net/G7W4e/1/](http://jsfiddle.net/G7W4e/1/)
* `application/json` - [Javascript Object Notation (JSON)](http://json.org/). Example: [http://json.parser.online.fr/beta/](http://json.parser.online.fr/beta/)

An usage example is `GET /courses accept:text/html`

If the `accept` header is absent, then the `text/html` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output instead.

### Interactive operation ###

If the application is called with empty arguments, then it should enter into an _interactive mode_.
In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. 
This repetition is stopped by the execution of a command with `EXIT` method.

### New commands ###

The developed application must support the following additional commands.

* `POST /courses/{acr}/classes/{sem}/{num}/students` - adds a new student to a class, given the following parameters
  * `numStu` - student number

* `GET /courses/{acr}/classes/{sem}/{num}/students` - shows all students of a class.

* `POST /courses/{acr}/classes/{sem}/{num}/groups` - adds a new group to a class, given the following parameter that can occur multiple times. If successful, the command must return the created group number.
  * `numStu` - student number (must already be enrolled in the class).

* `GET /courses/{acr}/classes/{sem}/{num}/groups` - shows all groups of a class.

* `GET /courses/{acr}/classes/{sem}/{num}/groups/{gno}` - shows the details for the group with number `gno`.

* `POST /courses/{acr}/classes/{sem}/{num}/groups/{gno}/students` - adds a new student to a group, given the following parameter that can occur multiple times (e.g. `numStu=12345&numStu=54321`).
  * `numStu` - student number.

* `DELETE /courses/{acr}/classes/{sem}/{num}/groups/{gno}/students/{numStu}` - removes a student from a group.

* `PUT /teachers/{num}` - updates an existent teacher, given _all_ required parameters.

* `PUT /students/{num}` - updates an existent student, given _all_ required parameters.

* `OPTIONS /` - shows all available commands.

* `EXIT` - ends the console application.
