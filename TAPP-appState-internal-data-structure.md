### DB data
```
"applicants": {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {  
    applicantId: {  
      "lastName": string,  
      "firstName": string,  
      "utorid": string,  
      "email": string,  
      "phone": string,  
      "studentNumber": string,  
      "address": string,  
      "dept": string,  
      "program": string,  
      "year": string,
      "notes": string,
      "fullTime": boolean
    }
  }  
}  
         
"applications": {  
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    applicantId: [{  
      "taTraining": boolean,  
      "academicAccess": boolean,  
      "prefs": [{
        "positionId": int,
        "preferred": bool          # whether this course is ranked above the other courses in the application
      }],
      "rawPrefs": string,  
      "exp": string,  
      "qual": string,  
      "skills": string,  
      "avail": string,  
      "other": string,  
      "specialNeeds": string  
    }]
  }
}

"assignments": {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    applicantId: [{
      "positionId": int,
      "hours": int,
      "id": int,                   # ID of the assignment itself
      "locked": bool
    }]
  }
}

"courses": {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    positionId: {
      "round": string,
      "name": string,
      "code": string,
      "campus": string,
      "instructors": [instructorId (int)],
      "estimatedPositions": int,
      "estimatedEnrol": int,
      "positionHours": int,
      "cap": int,
      "waitlist": int,
      "qual": string,
      "resp": string,
      "startDate": string,
      "endDate": string
    }
  }
}

"instructors": {
  "fetching": int,                 # count of currently active GET requests for this resource
  "list": {
    instructorId: name (string)
  }
}

"importing": int                   # count of currently active import requests to the database
```
### View data
```
"nav": {
  "roles": [string],                          # role(s) of current user
  "selectedRole": string,                     # selected role of current user
  "user": string,                             # username of current user
  "selectedTab": string,                      # selected tab/view
  "notifications": [string]                   # unread notifications
}

"alerts": [string]                            # active alerts

"selectedApplicant": applicantId (int)        # applicant to display in open applicant modal

"selectedRound": roundId (int)

"abcView": {
  "selectedCourses": [positionId (int)],
  "panelLayout": number,
  "panelFields": {
    positionId: {
      "selectedSortFields": [[int1, int2]],   # int1 is an index into the list of fields used by ApplicantTableMenu
                                              # int2 is the direction of the sort (-1 for down, 1 for up)
      "selectedFilters": {
        fieldIndex: categoryIndex (int)       # fieldIndex is an index into the list of fields used by ApplicantTableMenu
                                              # categoryIndex is an index into the list of categories for the field
      }
  }
}         

"un-"/"assignedView": {
  "selectedSortFields": [[int1, int2]],   # int1 is an index into the list of fields used by ApplicantTableMenu
                                          # int2 is the direction of the sort (-1 for down, 1 for up)
  "selectedFilters": {
    fieldIndex: categoryIndex (int)       # fieldIndex is an index into the list of fields used by ApplicantTableMenu
                                          # categoryIndex is an index into the list of categories for the field
}

"assignmentForm": {                       # used by AssignmentForm in the Applicant component
  "panels": [{
    "label": string,                      # panel header
    "expanded": boolean                   # whether the panel is expanded
  }],
  "tempAssignments": [{
    "positionId": int,
    "hours": int
  }]
}
```