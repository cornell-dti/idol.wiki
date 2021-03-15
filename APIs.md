IDOL currently has API for members and and teams, which utilize Firebase’s database operations. 

**Contents:**\
[Overview](#Overview)\
[Data Types](#Data-Types)\
[Member API](#Member-API)\
[Team API](#Team-API)

## Overview
The file `api.ts` starts an express server, checks for valid user sessions, and describes the REST endpoints for both members and teams. Firebase configuration takes place in `firebase.ts`.

The endpoint handlers are defined in `membersAPI.ts` and `teamAPI.ts`, while the DAO is defined in `dao/MembersDao.ts` and `dao/TeamsDao.ts`.

## Response Types and Error Codes
All endpoints return a status code and either the error message or the data on success. The status codes and error messages are according to HTTP response status codes.

**Error codes for members:**
200 - successful
401 - session user doesn’t exist in db
404 - member doesn’t exist in db
403 - user does not have permission to edit
400 - undefined email
500 - internal errors due to the db (various reasons)

**Error codes for teams:**
200 - successful
404 - members don’t exist in db *or* no team exists with the entered uuid
403 - user does not have permission to edit
400 - malformed teams or members on POST
500 - internal errors due to db (various reasons)

## Data Types
IDOL has defined the following data types for storing members and teams information.

`Role = `

`RoleDescrition = `

`Member = {}`
	
## Member API
`allMembers`
- Description: To get the information of all existing members.
-  authentication not required
- Return Type: AllMembersResponse

`setMember`
- Description: To add a member
- authentication required
- Permissions: Only admins or leads can add members
- Return Type: MemberResponse or ErrorResponse or undefined

`updateMember`
- Description: To update the information of an existing member
- authentication required
- Permissions: Only the same member, admins or leads can update a member’s information. The role, first name and last name for the member can only be updated by the admins or the leads.
- Return Type: MemberResponse or ErrorResponse or undefined

`getMember`
- authentication required
- Description: To get the information of an existing member
- Permissions: Only the same member, admins or leads can access the information of a member
- Parameter: email:string 
- Return Type: MemberResponse or ErrorResponse or undefined

`deleteMember`
- authentication required
- Description: To delete an existing member
- Permissions: Only admins or leads can delete members
- Parameters: email: string
- Return Type: MemberResponse or ErrorResponse or undefined

## Team API
`allTeams`
- REST: get
- Authentication: required
- Description: To get the information of all existing teams
- Permissions: none
- Return Type: AllTeamsResponse or ErrorResponse or undefined

`setTeam`
 - REST: post
- Authentication: required
- Description: To add a team
- Permissions: Only admins or leads can add a team
- Return Type: TeamResponse or ErrorResponse or undefined

`deleteTeam`
- REST: delete
- Authentication: required
- Description: To delete an existing team
- Permissions: Only admins or leads can delete a team
- Return Type: TeamResponse or ErrorResponse or undefined