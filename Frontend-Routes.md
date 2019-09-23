### FrontEnd Routes

`/`

**Components:**
* splashPage
* navBar


`/login` 

`/signup`

**Components:**
* registerForm
   * registerFormContainer


`/patients`

* patientIndexContainer
  * patientIndex
      * patientModalQuickShow (on click)
      * advancedSearchModal


`/patients/:patientId`

* patientShowContainer
  * patientShow
     (the below are tabs that will be displayed on the patientShow)
    * patientDemographicsShow
    * patientImagingShow
    * patientTasksShow
    * patientTaskForm
    * patientMedicalHistoryShow


`/patient/create`
`/patient/edit`

**Components:**
 * createPatientFormContainer
 * createPatient
 * createDemographics
 * createImaging
 * createTasks
 * createMedicalHistory


`/stats`

**Components:**
 * statsPageContainer
 * statsPage
 * barGraph
 * lineGraph
 * prettyGraph :)
 * search/filter... idk


