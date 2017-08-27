### TAPP
```
                                                       App
                                          ┌-------------┼--------------------------------------------------------┐
                                        Navbar       Router                                               ApplicantModal   
           ┌------------------------┬-------------------┴-------┬----------------------------┐                   |
        Courses                    ABC                Unassigned / Assigned               Summary            Applicant  
    ┌------┴-----┐           ┌------┴-------┐      ┌------------┴---------┐            ┌-----┴-----┐             |
CourseList  CourseForm(0..)  |              |  ApplicantTableMenu  ApplicantTable  ExportForm  ImportForm  AssignmentForm
                             |              |                                           
                         CourseMenu    CoursePanel(0..4)
                               ┌------------┴-----------┐
                        ApplicantTable(2)       ApplicantTableMenu
```