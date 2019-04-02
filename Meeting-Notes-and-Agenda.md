Meeting Notes and Agenda
===

Meeting Notes and Agenda: https://hackmd.io/UrryxDk-S16iGsOkW1m-jQ?both

Git Repo: https://github.com/onyiny-ang/chloroplasts

Zoom: https://zoom.us/j/4409978940

## April 22
| Present | Absent |
| ------ | ----------- |
|  | |

## April 15
| Present | Absent |
| ------ | ----------- |
|  | |

## April 8
| Present | Absent |
| ------ | ----------- |
|  | |


## April 1
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

RM ST 503B

Time Keeper: Dom

Note taker: Lindsey

**30-45 min**

- [Debrief/Midproject Retro](https://hackmd.io/O7gx-UyzQeSibZdGu90XBQ?both) (this is not a blame and shame. The focus is on events in the last iteration and not the people.) 
    - What happened in the last iteration 
        - what Specific, Measurable, Attainable, Realistic/Relevant, Timely (SMART) goals did we achieve?
        - what goals did we miss
        - 
    - What would we like to celebrate/remember/…
    - What areas need improvement?
    - What do we have the energy to improve in the next two weeks?
    - Appreciations (take a few minutes to share something that you really appreciate that someone else on the team did.)

**10 min**
- [Stage 3 Planning](http://www.cosc.brocku.ca/~bockusd/4f00/Stage3_18w.html) :poop::boom::
- New Issues: 
    - https://github.com/stroma-lamellae/chloroplasts/issues/80
    - https://github.com/stroma-lamellae/chloroplasts/issues/79
    - https://github.com/stroma-lamellae/chloroplasts/issues/76
    - Client Team:
        - Portal for test submission
        - Channel for sending to processor
        - Display Results
            - After the meeting, has our plan for this changed?
    - Processing Team:
        - Get the damn thing working for .java, .cpp, .c
        - Return degree of similarity/file (?)
        - Potential redesign of results xml/process in coordination with client team
            - disregard header files?
    - Testing (travis, test files, pytest, npm)
    - Make Issues associated with these

**30 min**
Potentially need time to discuss redesign of results (depending on how Friday goes)


### March 29 Scrum on Zoom @ 5:00
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

Follow up and todos from meeting with Bockus:

Need: Test page that links directly to engine--no need to be on server

Big issues with potential changes: Results

Results:
    - Pad results with 
    - show the whole file


Prepare for [retro](https://hackmd.io/UrryxDk-S16iGsOkW1m-jQ?both#April-1) on Monday


### March 27 Scrum on Zoom @ 7:30
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

- (Emilia) Drag and dropping files Questions
    - Jesse: No folder for new hook job (unless it's full of exclusions)
    - Sammi: Folder was intended for submissions
    - Emilia: Portal will have them so why do we even have drag and drop?
    - Sammi will change the submission upload mock up file to reflect what we talked about
- put backend together :crystal_ball: 
- print evolution of UI (Sammi)
- Follow up on Travis :construction_worker: 
- c++ plagiarism
- pytest :snake: 
- PRESENTATION PREP [10%](http://www.cosc.brocku.ca/~bockusd/4f00/Stage2_18w.html) :arrow_heading_up:
- [Presentation slides](https://docs.google.com/presentation/d/1W1E89FTxoZXmKt5Y6uHeAFbaigF2uJEKtEhxYHZtOCM/edit?usp=sharing)
- Meet tomorrow at 11 JBlock and see what happens.
- dress code? 


### March 26
| Present | Absent |
| ------ | ----------- |
| Domenic|  | 
| Trevor | | 
| Lindsey | | 

 Auth for submit/request post
  - encrypt licence key when licence is first entered into the database
  - licence in the header
 
 XML:
 - if results don't exist "here's an empty result"
 - if results don't have plagiarism "no results"
 - returning json: 
     - empty results
     - status (completed)
 - new table in database for jobs/userid
 - sanitize job ids (python uuid4) check for valid jobID (along with user and email) otherwise 403

Databases:
- postgres

Email:
- smtp ftw

## March 25
| Present | Absent |
| ------ | ----------- |
| | Jesse |
| | Domenic | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

RM ST 503B
Time Keeper: Jesse
Note taker: Dom

- Write up changelog (Sammi) Will show the log and request forms for review
    - ideas for test suite
        - TREVOR HAS AN [IDEA](https://hackmd.io/uKlEjnDkQ0KWobFrLuxaTg)! (and it's very good!)
        - Please fill out your test cases

 


We didn't even get to these :cry: 
- put backend together :crystal_ball: 
- print evolution of UI (Sammi)
- Follow up on Travis :construction_worker: 
- c++ plagiarism
- pytest :snake: 
- PRESENTATION PREP [10%](http://www.cosc.brocku.ca/~bockusd/4f00/Stage2_18w.html) :arrow_heading_up: 

### March 22 Scrum on Zoom @ 5:00
| Present | Absent |
| ------ | ----------- |
| | Jesse |
| | Domenic | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |
Jesse + Dom will be away

- directory issue (Emilia)
- authentication issue (Trevor)
- 

### March 20 Scrum on Zoom @ 7:30
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

- 


## March 18 
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |


RM ST 503B
Time Keeper: Emilia
Note taker: Jesse - [Notes Here](https://hackmd.io/pAI89PcEQKuUsImZ3m4eDw)

- Pipeline working end to end (client server will scrub, package, submit and send. Processing server (plagiarism?) will return some kind of result) (Jesse) :sparkles: 
- Some UI (Jesse, Trevor, Emilia) 
    - names on side bar of UI mock up not very good UX
    - list of todos for client team
- Dashboard Page will be working (Emilia) :tada:
- SASS style sheets (Sammi) :+1: 
- Write up changelog (Sammi) :notebook: 
- Test Harness (Lindsey) :heavy_check_mark: 
    - travis needs tests that actually test things
- Plagiarism for Java working end to end (Domenic + Lindsey) :checkered_flag: 



### March 15 Scrum on Zoom @ 5:00
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

### March 13 Scrum on Zoom @ 7:30
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

- Jesse is working on a bug in the pipeline
- Sammi reconsider he search bar--issue for next meeting
- mockup for the class list (Sammi)
- Set up Travis CI to run test jobs on project (Lindsey)

## March 11
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |


RM ST 503B
Time Keeper: Trevor
Note taker: Emilia

- Some implementation of ~~UI mock up~~ client server/portal (Jesse+Trevor)
- Updated view results page for review (Sammi) :sparkles: 
- tables. Mapping for hash values (Trevor) :chart: 
- Think about SRS update [Request Form](http://www.cosc.brocku.ca/~bockusd/4f00/Change-Request-Form.docx), [Logging Template](http://www.cosc.brocku.ca/~bockusd/4f00/Change-Request-Log-Template.docx)
- Code: Bring out your code for testing (Everyone) :100:  - merge files asap
- pipeline scrub -> client server -> processing server -> client server (Emilia, Jesse, Trevor, Domenic, Lindsey) :toilet: 
- plagiarism algorithm (Lindsey, Domenic) :dancers: 


### March 8 Scrum on Zoom @ 5:00
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| | Trevor | 
| Lindsey | | 
| | Emilia |
| Sammi | |


### March 6 Scrum on Zoom @ 7:30
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
|  |Lindsey | 
| Emilia | |
| Sammi | |


## March 4
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|Domenic |  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

RM ST 503B

Time Keeper: Sammi

Note taker: Trevor

- update on [UI mock ups](https://www.figma.com/file/vg5lxezj4kpT8iSb2jmPjC/Hook?node-id=3396%3A3107) (Sammi) :sparkles: 
- update on file hierachy script (Emilia) - awaiting the tables :sparkles: 
- pipeline of scrubber, client server/client portal, processing server, client server/portal should work for test files DEMO? (Emilia, Jesse, Trevor, Domenic, Lindsey) :yellow_heart: 
- plagiarism algorithm (MOSS like whatever we can put together in a week) :seedling: 
- authentication + file uploading + minimal structure--website in the 80s :dancers: :tada:
- :cry: 

### February 27 Scrum on Zoom
| Present | Absent |
| ------ | ----------- |
| Jesse | |
|| Domenic  | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

- Emilia: Where does database input go?
    - Jesse: Trevor's branch [client portal set up branch](https://github.com/tvand08/chloroplasts/tree/client-portal-setup/hook_system/client)
    - Database is up but doesn't have the appropriate table. Trevor and Jesse will make it
    - Emilia will make a PR when table is up
- Lindsey + Domenic trudging along with the plagiarism algorithm and documenting ideas [here](https://hackmd.io/JVilcm1ETTaeCxStgO8fRg?both)
    - got a tip from Cody about [Antlr](https://github.com/antlr/)
- Sammi will make the UI look pretty :sparkling_heart: :sparkles: 

## February 25
| Present | Absent |
| ------ | ----------- |
| Jesse | |
| Domenic | | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

RM ST 503B

Time Keeper: Lindsey

Note taker: Sammi

- Demo of Client server/portal and processing server preliminary communication
- update on scrubbing script (Emilia)
    --> should then names come from a class list or a database?
    --> when/who should the database be updated? (new student)
- update on security (2 min)
    - bcrypt - internal hashing algorithm
        - salts before input to hashing algorithm
        - simpler table in database
        - client/server configurations
- update on plagiarism algorithm research (Dom + Lindsey) (5 min)
    - Domenic + Lindsey will look for coding samples for testing. [Idea Doc](https://hackmd.io/JVilcm1ETTaeCxStgO8fRg)
    - by Friday client server group will have scrubbed zipped files for processing server

- update on client server/portal progress (Jesse + Trevor) (10 min)
     
### February 22 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey ||
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |

## February 19

| Present | Absent |
| ------ | ----------- |
| Jesse | |
| Domenic | | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

Time Keeper: Dom

Note taker: Lindsey

Zoom Meeting 6:30pm - 8:30pm: https://zoom.us/j/4409978940

- Demo from processing server team
- Demo from client server and client portal team
- Discussion of next steps
    - algorithms for scrubbing
    - algorithms for plagiarism detection
    - xml generation

- Decide on Deliverables for phase 2 of development


### February 15 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - met with Dom & Emilia to go over the processing server design  <br> - merged Dom's PR|
Domenic | |
Trevor | - Generated project for client portal<br>- forked repo |
| Emilia | - Met with Lindsey and Dom to go over the processing server design <br> - Went through the Processing Server code individually to gain full understanding|
| Jesse | |
| Sammi | |


### February 13 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - set up git repo and issues and some other administrivia that I don't remember <br> - reviewed Dom's PR|
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |


### February 11

| Present | Absent |
| ------ | ----------- |
| Jesse | |
| Domenic | | 
| Trevor | | 
| Lindsey | | 
| Emilia | |
| Sammi | |

RM ST 503B

Notetaker: Dom 

Time Keeper: Jesse

- Confirm Reading Week plan for meetings (Monday over Zoom tentatively 8:30pm) <2 min
- Revisit [Hashing out the Client/Processing Server](https://hackmd.io/9cxPletUTRa7kCRYGWk6-A) ~30-45 min
- Detail next steps (ie. hashout basic structure to work within) ~15-20min
- Confirm details of program
    - Language (C#, web based (Angular?)?)
    - Storage/Repo
    - Tools to parse and identify similar code
    - etc?

### February 8 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | |
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |

RM ST 503A
Notetaker: Jesse  https://hackmd.io/aIs_leUWQlW2fJVuR36AGw
Time Keeper: Emilia

- Coding phase discussion
- [Hashing out the Client/Processing Server](https://hackmd.io/9cxPletUTRa7kCRYGWk6-A)
- Reading Week plan for meetings

### February 6 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - haven't done anything for 4F00 since handing in the req doc. <br> - will start looking into algorithms/thinking of ways to break up stage 2 tomorrow |
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |

# ---* FEBRUARY 5th SUBMISSION 1 DUE *---

## February 4

Meeting Cancelled, Requirements Document v1  Submitted

### February 1 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - Made formatting edits to the final edit and responded to all trivally fixable comments <br> - Once the other comments are addressed, I'm pretty much at LGTM |
Domenic | - Did my final review of the specifiations document |
Trevor | |
| Emilia | - Went through the specification document |
| Jesse | |
| Sammi |- Added sentence about Hook being a competitor to MOSS in the Project Scope <br> - Completed read through of RS document|

### January 30 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - Haven't done much yet. Will start looking over the document tomorrow|
Domenic | - Made my changes to Non-Functional Requirements |
Trevor | |
| Emilia |- Added the last Use Case (Export/Import Archived Submisions) |
| Jesse | |
| Sammi | |

## January 28
| Present | Absent |
| ------ | ----------- |
| Lindsey | |
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |

RM ST 503B
Notetaker: Emilia
Time Keeper: Trevor

**Due date for 2nd Review of Requirements Doc**

- Discuss outstanding issues from the Requirements Document (?)
- Go through all the comments in the Specification Document

- Open floor -- please fill in with anything else you want to discuss before the meeting!

- Everyone should fix up their respective sections after the meeting and read through the entire document to ensure there aren't any glaring omissions. Aim to be done by Friday but could push it til Monday if we need a final meeting. 


### January 25 Scrum Update 

**Due date for 1st Review of Requirements Doc**

| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - Completed initial review of Introduction <br> - Skimmed entire document and updated Overall description to be mostly consistent, still some kinks to work out|
| Domenic | -Reviewed External Interface Requirements |
| Trevor | - Started intitial review of Introduction <br> - Waiting on access for Reviewing|
| Emilia | -Completed initial review of Functional Requirements <br> -Realized some more use cases I could add to my part. Hoping to get that up by the EOD Friday. So that at least the second reviewer can see them. <br> -Finished adding inconsistencies found while reviewing Functional Requirements to the Use Cases |
| Jesse | - Reviewed Use Cases <br> - Replied to comments on Software Features |
| Sammi | - Met with Lindsey and updated introduction section <br> - commented/suggested edits on both Overall Description and Use Cases |

### January 23 Scrum Update 
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - Uploaded updated notes <br> - Assigned reviewers and deadlines for Requirements Document <br> - Action item to get an answer from Bockus re: student submission|
Domenic | |
Trevor | |
| Emilia |- Made all necessary changes to the Use Cases <br> - Ready for initial review |
| Jesse | |
| Sammi | |


## January 21
| Present | Absent |
| ------ | ----------- |
| Lindsey | |
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |

RM ST 503B

Notetaker: Trevor

Time Keeper: Sammi

**Deadline for first draft of Requirements Document**

- Proposal to rotate notetaker and time keeper role for each meeting (2 min)
- Discuss details required for external interface requirements (Trevor 15 min)
- Discuss other sections and lingering questions--start with those that are most confident with what they have (30 min - 1 hour)
- Combine Document (or make action item known to everyone, time sensitive)
- Assign Reviewers to each section (time sensitive)
    - Initially:
        - Jesse + Emilia
        - Trevor + Dom
        - Lindsey + Sammi

**Whiteboard Picture about student submissions**

<img src="https://i.imgur.com/dGbqsDs.jpg" width="400" height="500">


### January 18 Scrum Update
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - Added a few things to the overall description <br> - looking into transferring ownership of repo |
| Domenic |- Revised Non-Functional Requirements |
| Trevor | - Finished work on External interfaces <br> - Have a few unanswered questions that need to be answered in Jan 21 meeting |
| Emilia | - Completed User Stories <br> - Note: Unable to update the Spec Doc as I only have Read Only access|
| Jesse | - Was quite sick, so not much done. <br> - Worked on System Features, much more involved then first thought. |
| Sammi |- continued editing Introduction section of document |


### January 16 Scrum Update
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - Asked Bockus questions re:last meeting, see notes below <br> - Looked into private repo owned by org, not possible, Considering other options <br> - Continuing work on requirements doc tomorrow|
| Domenic |- Created first draft on non-functional requirements for specifications document |
| Trevor | - Started working on External interfaces documentation |
| Emilia | - Did some work on the Use Cases <br> - Hoping to finish and get them up on the spec doc by Friday|
| Jesse | |
| Sammi |- Editing first draft of introduc(k)tion <br> - thanks for the cheese |

# January 14
| Present | Absent |
| ------ | ----------- |
| Lindsey | |
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |

RM ST 503B

Notetaker: Sammi

Timekeeper: Lindsey (unofficial)

- Architecture Deliverable ([UML](https://github.com/onyiny-ang/chloroplasts/issues/2) Review) (15 min ?)- Domenic
- Requirements Specification sections (30 min+)
    - Each member of the group should talk about what they are planning to write for their section to get feedback from the group
- **Requirements Specification Deliverable - First Draft due January 23rd (tentative)**

- **Questions for Bockus:**
    - This is a working document, right? ie. the point is to have _something_ not something final. YES
    - Are bullet points ok/lists/point form? To a degree, can especially improve readability of document (numbering and using multilevel numbering 1.2, 1.3 etc.), autogenerate table of contents with subsections/embedded content
> [name=Trevor Vanderee] Were we going to mention something to bockus about our discussion i.e. rules on what needs to be stored/scrubbed? or are we discussing at the next meeting?
>


### January 11 Scrum Update
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey | - created issues and milestone for stage 1 and assigned group members <br> - created git workflow [WIP](https://github.com/onyiny-ang/chloroplasts/wiki/Github-Workflow-%5BWIP%5D) <br>  |
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |

### January 9 Scrum Update
| Team Member | Scrum Entry |
| ------ | ----------- |
| Lindsey |  - Wrote up group expectations working document <br> - Booked library rooms for next 2 meetings <br> - updated notes on github |
Domenic |- Reviewed Requirements Specification Document <br> - Went through open issues on Github |
Trevor | - Reviewed project template <br> - Examined updated repo README |
| Emilia | - Reviewed project template <br> - Reviewed the notes on github|
| Jesse |- Reviewed project template <br> - Looked at GitHub stuff |
| Sammi |- Reviewed project template <br> - Cheese |

# January 7
| Present | Absent |
| ------ | ----------- |
| Lindsey | |
Domenic | |
Trevor | |
| Emilia | |
| Jesse | |
| Sammi | |


- [Group Expectations](https://github.com/onyiny-ang/chloroplasts/wiki/Group-Expectations) (2 hours)
    - Agree upon common goals/expectations for the project (workload, marks, availability)
    - Outline guidelines and responsbilities that we will hold each other to
    - Determine some effective ways to address issues
    [Group Expectation Document](https://github.com/onyiny-ang/chloroplasts/wiki/Group-Expectations-Document)

~~- Details of program and establishing domain experts (15 min)
    - Language (C#, web based?)
    - Storage/Repo
    - Tools to parse and identify similar code
    - etc?~~

~~- Architecture Deliverable (UML or other Diagram of Tool): not especially urgent (20 min)~~