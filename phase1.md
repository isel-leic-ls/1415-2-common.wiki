# Project #

## Goals ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system to support academic activities.
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain ##

* Course (a curricular unit such as "Software Laboratory")
  * A course has an unique name (e.g. "Software Laboratory") and an acronym (e.g. "LS").
  * A course has a coordinator teacher.
  * For each semester, there may be zero or more classes ("turmas").

* A semester is characterized by
  * The year (start year and end year), such as "1415".
  * The semester in the year ("winter" or "summer").
  * It is usual to represent a semester with a string such as "1415v".

* Class ("turma")
  * A class is associated with a course and a semester. There may be multiple classes for the same course in any given semester, with different identifiers (e.g. "D1" and "N1").
  * A class has one or more teachers, and a teacher teaches in one or more classes on a given semester.

* Users
  * There are two types of users: teachers and students.
  * A student can also be a teacher (e.g. "teaching assistants").
  * Each user has a name and an email address.
  * Each students has a unique number.
  * Each teacher has a unique number.

* Groups
  * A group is a set of one or more students, formed in the context of a class. The maximum number of students may be different for each class.

## Management application ##

On the first phase, the interaction with the information system is done via commands for a console application. Each application execution performs one and only one command, presenting the command result on the standard output.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where
* the `method` defines the type of action to perform (e.g. `GET` or `POST`). It isn't related with the Java method concept.
* the `path` defines the resource on which the command is executed.
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=LS&description=software+laboratory`).

## Phase 1 requirements ##

For phase 1, the management application must support the following commands.

### User management ###

* `POST /teachers` - creates a new teacher, given the following parameters
  * `num` - teacher number.
  * `name`- teacher name.
  * `email` - teacher email.
  * Example: `POST /teachers num=1207&name=Pedro+Félix&email=pedrofelix@...`.

* `POST /students` - creates a new student, given the following parameters
  * `num` - student number.
  * `name`- student name.
  * `email` - student email.

* `GET /users` - shows all users.
* `GET /teachers` - shows all teachers.
* `GET /students` - shows all students.
* `GET /teachers/{num}` - shows the teacher with number `num` (e.g. `GET /teachers/1207`).
* `GET /students/{num}` - shows the student with the number `num`.

### Course management ###

* `POST /courses` - creates a new course, given the following parameters
  * `name` - course name.
  * `acr` - course acronym.
  * `teacher` - number of the coordinator teacher.
* `GET /courses` - shows all courses.
* `GET /courses/{acr}` - shows the course with the `acr` acronym (e.g. `GET /courses/ls`).

### Class management ###

* `POST /courses/{acr}/classes` - creates a new class on the course with `acr` acronym, given the following parameters
  * `sem` - semester identifier (e.g. `1415v`)
  * `num` - class number - (e.g. `D1`)
* `GET /courses/{acr}/classes` - shows all classes for a course
* `GET /courses/{acr}/classes/{sem}` - shows all classes of the `acr` course on the `sem` semester
* `GET /courses/{acr}/classes/{sem}/{num}` - shows the classes of the `acr` course on the `sem` semester and with `num` number.

### Teacher management ###

*  `POST /courses/{acr}/classes/{sem}/{num}/teachers` - adds a new teacher to a class, given the following parameters
  * `numDoc` - teacher number
* `GET /courses/{acr}/classes/{sem}/{num}/teachers` - shows all teachers for a class.
* `GET /teachers/{num}/classes` - shows all classes for the teacher with `num` number.

## Non-functional requirements ##

The following non-functional requirements will be highly valued. 
* Readability.
* Testability, including on machines not belonging to the development team.

## Delivery date ##

The project must be delivery until April 11 (end of week 5), via the creation of a `0.1.0` tag on the GitHub repository.