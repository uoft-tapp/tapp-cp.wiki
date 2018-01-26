## cp_admin/hr_assistant view

### DB data
```
"ddahs": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    ddahId: {
      "offer": offerId (int),
      "position": positionId (int),
      "department": string,
      "supervisor": string,
      "tutCategory": string,
      "optional": boolean,
      "requiresTraining": boolean,
      "allocations": [{
        "id": int,
        "units": int,
        "duty": dutyId (int),
        "type": string,
        "time": int
      }],
      "trainings": [trainingId (int)],
      "categories": [categoryId (int)],
      "superSignature": string,
      "superSignDate": string,
      "authSignature": string,
      "authSignDate": string,
      "studentSignature": string,
      "studentSignDate": string,
      "link": string,
    }
  }
}

"offers": {
  "fetching": int,                           # count of currently active GET requests for this resource
  "list": {  
    offerId: {                               # offer.id
      "applicantId": int,                    # offer.applicant_id
      "firstName": string,                   # offer.applicant.first_name
      "lastName": string,                    # offer.applicant.last_name
      "studentNumber": int,                  # offer.applicant.student_number
      "email": string,                       # offer.applicant.email
      "position": positionId (int),          # offer.position_ide
      "course": string,                      # offer.position
      "session": sessionId (int),            # offer.session.id
      "hours": int,                          # offer.hours
      "nagCount": int,                       # offer.nag_count
      "status": string,                      # offer.status
      "hrStatus": string,                    # offer.hr_status
      "ddahStatus": string,                  # offer.ddah_status
      "sentAt": string,                      # offer.send_date,
      "printedAt": string,                   # offer.print_time
      "link": string,                        # offer.link
      "note": string,                        # offer.commentary
    }
  }
}

"sessions": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    sessionId: {
      "year": int,
      "semester": string,
      "pay": number
    }
  }
}

"importing": int                              # count of currently active import requests to the database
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

"selectedSortFields": [[int1, int2]]          # int1 is an index into the list of fields used by TableMenu
                                              # int2 is the direction of the sort (-1 for down, 1 for up)
"selectedFilters": {
  fieldIndex: categoryIndex (int)             # fieldIndex is an index into the list of fields used by TableMenu
                                              # categoryIndex is an index into the list of categories for the field
}

"selectedSession": sessionId (int)
```

## instructor view

### DB data
```
"categories": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    categoryId: description (string)
  }
}

"courses": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {
    positionId: {
      "name": string,
      "code": string,
      "campus": string,
      "session": sessionId (int),
      "estimatedEnrol": int,
      "cap": int,
      "waitlist": int,
      "instructors": {
        instructorId: string
      }
    }
  }
}

"ddahs": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    ddahId: {
      "offer": offerId (int),
      "position": positionId (int),
      "department": string,
      "supervisor": string,
      "tutCategory": string,
      "optional": boolean,
      "requiresTraining": boolean,
      "allocations": [{
        "id": int,
        "units": int,
        "duty": dutyId (int),
        "type": string,
        "time": int
      }],
      "trainings": [trainingId (int)],
      "categories": [categoryId (int)],
      "superSignature": string,
      "superSignDate": string,
      "authSignature": string,
      "authSignDate": string,
      "studentSignature": string,
      "studentSignDate": string,
      "link": string,
    }
  }
}

"duties": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    dutyId: description (string)
  }
}

"offers": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    "position": positionId (int),
    "status": string,
    "ddahStatus": string,
    "firstName": string,
    "lastName": string,
    "utorid": string,
    "hours": int
  }
}

"templates": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    templateId: {
      "name": string,
      "optional": boolean,
      "requiresTraining": boolean,
      "allocations": [{
        "id": int,
        "units": int,
        "duty": dutyId (int),
        "type": string,
        "time": int
      }],
      "trainings": [trainingId (int)],
      "categories": [categoryId (int)],
    }
  }
}

"trainings": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    trainingId: description (string)
  }
}
```
### View data
```
"nav": {
  "roles": [string],                          # role(s) of current user
  "selectedRole": string,                     # selected role of current user
  "user": string,                             # username of current user

  "notifications": [string]                   # unread notifications
}

"alerts": [string]                            # active alerts

"ddahWorksheet": {
  "supervisor": string,
  "optional": boolean,
  "requiresTraining": boolean,
  "allocations": [{ 
    "id": int, 
    "units": int, 
    "duty": dutyId (int),
    "type": string,
    "time": int 
  }],
  "trainings": [trainingId (int)],
  "categories": [categoryId (int)],
  "changed": boolean                          # whether the ddah been changed since it was last saved
}

"selectedDdahData": {
  "type": string,                             # one of { 'template', 'offer' }
  "id": offerId (int) or templateId (int)
}
```