<dl class="dl-horizontal">
  <dt>Course</dt>          <dd>CSE 405 Server Programming</dd>
  <dt>School</dt>          <dd>CSUSB</dd>
  <dt>Quarter</dt>         <dd>Winter 2018</dd>
  <dt>Prerequisites</dt>   <dd>CSE 322 or or knowledge of Web programming</dd>
  <dt>Class meetings</dt>  <dd>100% online: no on-campus meetings</dd>
  <dt>Textbook</dt>        <dd>Various readings available for free on the Web</dd>
  <dt>Instructor</dt>      <dd>Dr. David Turner, dturner@csusb.edu</dd>
  <dt>Office hours</dt>    <dd>Mon 1:00 - 4:00, Thurs 3:00 - 4:00, JB 307b</dd>
  <dt>Teaching Assistant</dt> <dd>Amit Lawanghare, amitl@coyote.csusb.edu</dd>
  <dt>Course website</dt>  <dd><a href="https://github.com/csusbdt/405-2018-winter/wiki">https://github.com/csusbdt/405-2018-winter/wiki</a><dd>
</dl>

## Course Format

This course is 100% Web-­based. There are no exams. All reading material is freely available on the Web. Your grade is based on the timely completion of a sequence of assignments, which are maintained on [the course website](http://github.com/csusbdt/405-2018/wiki).

You will maintain your work in a private remote Git repository.  Make sure to grant the instructor and teaching assistant read access to your repository. We will evaluate your work by reading and running your source code.

## System Requirements

You can do all required work in this course with free software. If you need a computer, you can work on the computers in the lab rooms JB 358, JB 359 and JB 360. The open times for accessing these labs are available from the CSE website or by contacting the CSE main office.

## Course Goals

The goal of this course is to increase your understanding of server programming. Certain topics covered in this course are common to all server programming problems, such as communication protocols, authentication, security, database access, and logging. Other topics are specific to the development environments of individual projects, such as Node.js and PostgreSQL. Therefore, the course encourages the acquisition of knowledge that is common to all server programming problems while developing specialized skills.

The techniques that you learn in this course for building Web applications can be applied to solve a larger set of programming problems that rely on the HTTP protocol, including native desktop and mobile applications that store application state in the cloud and interact with other users and systems.

## Labs/Assignments

In this course, you will complete a sequence of assignments. The assignments involve research, programming and problem solving.

Programs that are incorrect or do not solve the stated problem will lose some or all points.

Work that is submitted late will lose some or all points.

Source code that is copied from outside sources without mention of its source will be considered plagiarism.
Source code taken from outside sources needs to be commented to show from where the code was obtained.
Not all source code taken from outside sources -- even when described as such -- will be accepted
as fulfilling the requirements of an assignment because it may defeat the purpose of the assignment,
which is to develop programming skills.  If in doubt, check with the instructor
whether using a particular outside piece of code is acceptable for the assignment. 

Writing a program to produce required behavior is not good enough for a full score in this class; you must also write code that is readable by humans.  Program readability is important because real ­world programs are read over and over again in the process of fixing bugs and adding new functionality.  Program readability will be evaluated according to the following set of criteria.


| Criterion | Description |
|-----------|-------------|
| Cleanliness | Have unnecessary variables and logic been removed from the code? |
| Logical indentation | Does indentation show logical structure? |
| Consistent indentation | Does indentation follow a consistent policy? |
| Portable indentation | If tabs are used for indentation, are they used everywhere instead of spaces? <br><br> Keep in mind that tabs display differently in different viewing and editing tools.  This is a problem if you mix spaces with tabs to achieve indentation.  If you use tabs, then make sure that you do not use spaces anywhere in your code to achieve indentation. |
| Logical spacing | Does spacing show logical structure? |
| Consistent spacing | Does spacing follow a consistent policy? |
| Expressive and clear naming | Do variables, functions and classes have names that clearly express their purpose in the program? |
| Clear responsibilities | Are responsibilities of functions and classes clear and consistent with their names? Is the code structured to avoid reliance on side effects produced by functions? |
| Necessary comments | Are comments included when needed? |
| Unnecessary comments | Are superfluous comments omitted? |
| Spelling | Are user-defined identifiers free of spelling errors? Are comments and other documentation free of spelling and grammatical errors? |
| Nonredundant | When 2 or more places inside a program need to perform the same activity, is that activity defined as a function and called as such from where it is needed? |
| Robust to changes | Does the code avoid breakage problems when modified. For example, the following code is not robust to changes. <br><code>var s = 'hello';</code><br><code>print 'The length of the string is ' + 5;</code><br>This should be rewritten as follows.<br><code>var s = 'hello';</code><br><code>print "The length of the string is " + s.length;</code> |
| Organization | Is source code well organized into files and folders? |

Keep in mind that tabs display differently in different viewing and editing tools.  This is a problem if you mix spaces with tabs to achieve indentation.  If you use tabs, then make sure that you do not use spaces anywhere in your code to achieve indentation.

## How to submit work

In general, each assignment in the course will correspond to a folder in your remote Git repository.
You submit work by sending the teaching assistant and instructor an email to let us know you are submitting the assignment.
After you submit work on an assignment for evaluation, we are willing to discuss with you the reasons for the
score you receive, but we will not accept additional work in order to improve your score on the assignment.

## Plagiarism

You should do the coding assignments on your own without copying code from other students or outside sources. If you see a situation where you think it is OK to embed the work of another in your program, than include a note in your source code that identifies the source of the code and send me an email to check whether this is acceptable for the purpose of completing an assignment.

## Grading



Your score will be computed by dividing the total of all points earned by the total possible points. The following scale will be used to assign a letter grade. 

| Percent  | Grade |
|----------|:-----:|
| 94 - 100 |   A   |
| 90 - 93  |   A-  |
| 87 - 89  |   B+  |
| 83 - 86  |   B   |
| 80 - 82  |   B-  |
| 77 - 79  |   C+  |
| 74 - 76  |   C   |
| 70 - 73  |   C-  |
| 67 - 69  |   D+  |
| 63 - 66  |   D   |
| 60 - 62  |   D-  |
|  0 - 59  |   F   |

## Students with Disabilities

If you are in need of an accommodation for a disability in order to participate in this class, please let me know as soon as possible, and also contact Services to Students with Disabilities at UH-183, (909)537-5238. You are advised to establish a buddy system and alternate in the class if you require assistance in the event of an emergency. Individuals with disabilities should prepare for an emergency ahead of time by instructing a classmate and the instructor.

## Academic Regulations and Procedures

See the CSUSB Bulletin of Courses for the University's policies on course withdrawal, cheating, and plagiarism.

## Computer Science and Engineering Club

The [Computer Science and Engineering Club](http://cse-club.com/) is a student-run organization that uses a combination of email and campus meetings to plan events, ask and answer technical questions, post job and internship openings, and discuss other topics of interest to computing majors at CSUSB. Club­-sponsored events include seminars, workshops, tutoring and fun activities.