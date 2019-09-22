``` js

**Users**
{
 firstName: string,
 lastName: string,
 email: string,
 password: string,
 affiliation: string,
 privileges: string, includes: [admin, collaborator],
 pendingPriv: boolean,
}


**Patient Master:**
{

 researchID: string,
 vistitDate: date,
 relatedRecord: array of integers,
 consent: boolean,
 demographics: demographicSchema,
 medication: medicationSchema,
 medicalHistory: medicalHistorySchema,
 imaging: imageSchema,
 tasks: taskSchema
 
}

**Demographics:**

{
 userId: integer,
 birthDate: date,
 age: integer,
 gender: string [includes: M, F],
 ethnicity: string [includes: Caucasian, African American, Asian, MiddleEastern]
 languageDominance: string [includes: left, right],
 dominantHand: string, [includes: L, R],
 surgeryDate: date,
 nativeLanguages: string, [includes: ??]
}

**Medication:**

{
 name: string,
 purpose: includes: [epilepsy, depression, anxiety, pain]
}

**Medical History**

{
 BDI: integer,
 BAI: integer,
 epilepsyDiagnosis: string [includes: MTL, etc..],
 previousResection: boolean,
 neuroPace: boolean,
}

**Experimental Tasks**
{
 name: string [includes: list],
 date: date,
 researchers: includes [users],
 notes: text
}
```