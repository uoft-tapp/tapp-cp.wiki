### DB data
```
"offers": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    offerId: {                                # offer.id
      "applicantId": int,                    # offer.applicant_id
      "firstName": string,                   # offer.applicant.first_name
      "lastName": string,                    # offer.applicant.last_name
      "studentNumber": int,                  # offer.applicant.student_number
      "email": string,                        # offer.applicant.email
      "contractDetails": {
        "position": string,                   # offer.position
        "sessionalYear": int,                # offer.session.year,
        "sessionalSemester": int,            # offer.session.semester,
        "hours": int,                         # offer.hours,
        "startDate": string,                 # offer.session.start_date
        "endDate: string,                    # offer.session.end_date
        "pay": int,                           # offer.session.pay
        "link": string,                       # offer.link
        "signature": blob,                    # offer.signature
      },
      "contractStatuses": {
        "nagCount": int,                     # offer.nag_count
        "status": string,                     # offer.status
        "hrStatus": string,                  # offer.hr_status
        "ddahStatus": string,                # offer.ddah_status
        "sentAt": string,                    # offer.send_date,
        "printedAt": string,                 # offer.print_time
      }
    }
  }
}

"sessions": {
  "fetching": int,                            # count of currently active GET requests for this resource
  "list": {  
    sessionId: {
      "year": int,
      "startDate": string,
      "endDate": string,
      "semester": string,
      "pay": int
    }
  }
}

"importing": int                              # count of currently active import requests to the database
```
### View data
```
"role": string,                               # instructor or administrator
"user": string,                               # username of current user

"notifications": [string]                     # unread notifications

"alerts": [string]                            # active alerts

"selectedSortFields": [[int1, int2]]          # int1 is an index into the list of fields used by TableMenu
                                              # int2 is the direction of the sort (-1 for down, 1 for up)
"selectedFilters": {
  fieldIndex: categoryIndex (int)             # fieldIndex is an index into the list of fields used by TableMenu
                                              # categoryIndex is an index into the list of categories for the field
}