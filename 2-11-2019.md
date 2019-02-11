# Meeting Notes 02/11/2019

Next meeting will take place on Monday February 18 on Zoom, check the meeting notes and agenda document for link. ~~Will be at the same time as normal.~~ Jokes will be later in the night, Lindsey will let us know when.

## The Result Dilemma
- Instructor will send initial request to server to the processing server to start processing results then store the results on the server.
- Then the client will send another request to the processing server to get results once an email is sent to the client that their results are ready.

- Possibility of having automatic polling based on ETA to get the results 

- We will stick with the simpliest process for now and keep it possible for future features

## Communication between Servers

- Will have 2 teams, one working on client server one working one processing server.

- Check [Issue #20](https://github.com/stroma-lamellae/chloroplasts/issues/20) for how the communication will happen between the server.

- Look somewhere to be determined for the XML format for the response from the processing server. 
## Student Submission Structure Discussions

- We could use a hash function to hash every file and put it in a DB.
- Other option was to just use a file structure.
- Make sure to unzip the files since some courses make students submit zip files
- Check [Issue #20](https://github.com/stroma-lamellae/chloroplasts/issues/20) for folder structure

## The Avengers Groups (Teams)

#### UI/UX 
- Sammi

#### Client Server/ Portal
- Jesse/ Trevor
- <sup> <sup>dom</sup> </sup>

#### Processing Server
- Dom/ Lindsey/ Emilia

#### Algorithm Design
- ????