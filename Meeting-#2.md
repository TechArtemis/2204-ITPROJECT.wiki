# Meeting Minutes ( Date placeholder ) 

[Link text Here](https://link-url-here.org)

## Meeting summary points

1. Final scope workflow
2. Finalizing details on MVPS
3. Connecting front end design to back end functions

### Team members attended

* Steven Uhm
* Ryan Urbien
* Alejandro Jesus Martin
* Lorenz Castillo
* Emil-Jan-Sangil

#### Meeting Notes

* Taking out login and just using single sign on
* Talking about student alumni and sending verification link or code
* Using regex for student email "student.vcc.ca"
* Three mvps student,admin,and company job form
* Front end team checking work flow and requesting resume form page and talking about property fields 
* Talking about faculty page for approval and disapproval
* Back end workflow talking about taking out the company schemas and saving it for later for a feature
* Saving the data for job posting into fields that can be stored into a database that later can be viewed and accessed for admins to approve or 
  disapprove and then if approved it would be stored in the job posting and it would only retrieve the approved enum posting change the status to pending 
  to approved and re saved with an updated id
* Talked about storing the data for job postings
* Talked about uploading resume and text files on cloudinarys
* Talked about storing the cover letter text field on mongoDB


### Questions asked

* What did you work on this week?
* What do you plan on working on going forward? 
* Did you have any troubles on the process so far? 
* If so can discuss the troubles and what might stop you from going forward and how can you improve?

### Steven Uhm

**What did you work on this week?**

I worked on finalizing the work flow for each team. Focused on what our final scope was targeting and that was having a student profile where they can see available job postings, upload their resume, and having this same access for our CST alumni. Another part of our final scope is how the companies job posting data was being stored to be viewed by faculty and students. The faculty would have the functionality of approving or disapproving job postings which would then in turn post the data onto the student page. Also worked on the dependency graph and worked on some code for the company job posting form. 

**What do you plan on working on going forward?**

I plan to code out more functionality for the forms and how that data is going to be used across our application. I also plan to review and collaborate with team members to see how the general processes are going forward. I also plan to schedule additional meetings with external stakeholders.

**Did you have any troubles on the process so far?**

A couple troubles that we have that we plan to work on were summed up in these questions 

How are you connecting the single sign on service and are we able to connect it to our page? 

How to you make sure the student email is connected to CST? 

What are the unique identifiers for CST students?

Do CST alumni have access to their student emails after their graduated? 

How long would we store the history for the approved and disapproved logs? "31 days"?

How to prove you're an alumni?

These questions required a bit more thought into how we're going to implement on our page. 

**If so can discuss the troubles and what might stop you from going forward and how can you improve?**

We plan to improve on the questions stated above by having an in depth discussion with our external stakeholder and also finding out more information on how the school implemented the service on their page. Also saving the data for job posting into fields that can be stored into a database that later can be viewed and accessed for admins to approve or disapprove and then if approved it would be stored in the job posting and it would only retrieve the approved enum posting change the status to pending to approved and re saved with an updated id. 



## Ryan Urbien

### What did you work on this week?

I worked on the wire framing and doing a bit of research on design from different school websites (such as UBC, KPU, BCIT) that has co-op programs as well.

### What do you plan on working on going forward?

Going forward, the frontend team plan on the finalizing the design and focusing more towards on implement design to code. Also, the team set up a meeting with Reza to laid out the design and what tech stack we’re planning on using.

### Did you have any troubles on the process so far?

So far, issues we dealt with throughout the process was creating a visualization for the flow of the project.

### If so can discuss the troubles and what might stop you from going forward and how can you improve?

Having a clear understanding of the whole flow of the project, from front to back would improve the pace of the team because their won’t be any miscommunication between the backend or frontend and also, everyone are on the same page going forward.



## Alejandro Jesus Martin

### What did you work on this week?

Worked on actions for the API calls to the back-end using Mongoose. Co-wrote the schema updates. Checked the pull requests

### What do you plan on working on going forward?

Refining the actions, working on the API with Emil. We plan on using REGEX for checking in the front-end.

### Did you have any troubles on the process so far?

Just getting a FINALIZED version of the back-end, we're still communicating with one of our stake-holder on how to verify if a student is a CST student.

### If so can discuss the troubles and what might stop you from going forward and how can you improve?

Nothing is stopping progress, it just takes time to verify parts of the website.


## Lorenz Castillo

### What did you work on this week?

I finished planning out all the designs that we know of so far along with Ryan, as well as configured my IDE to be using Sass and Tailwind, and then I got started on a bit of the job postings page

### What do you plan on working on going forward?

I plan on finishing the job postings page, job detail page and possibly the find jobs page

### Did you have any troubles on the process so far?

I found that I didn't have too much time to work on the Co-op page unfortunately, I ended up getting really held up from one giant assignment from another class and I didn't want to leave it out. Now I just have to catch up from that now.

### If so can discuss the troubles and what might stop you from going forward and how can you improve?

I could've definitely finished it earlier or faster, I did start the other class's assignment early but I ended up splitting my work throughout multiple days too much. I should be trying to find room for other classes, especially this class


## Emil Jan Sangil

### What did you work on this week?

I worked on the proposal user story which are plan A and Plan B. Implemented the Mongodb database and cloudinary. Added action for the student, admin and jobposting.

### What do you plan on working on going forward?

I am planning of working on the implementation of the MongoDB and Cloudinary, and if we have more time and information I will change the schemas/model that the client wants.

### Did you have any troubles on the process so far?

Yes

### If so can discuss the troubles and what might stop you from going forward and how can you improve?

We need to know the final flow from the client so we can finalize the data model that we need to use but we are doing a simple data model just to make the backend working.

