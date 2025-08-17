## Planned Questions

### 1. Data Definitions and Sample Data 

Further clarification of some entities, such as `AggregatedAwards`.<br>
We have referred to the TCSI website for data definitions, but there are still some areas of confusion.<br>
Would it be possible to share data dictionaries, table definitions, or sample data if available?<br>
This would greatly help us understand the structure and identify real-world relationships within the data.<br>

> Ziang is going to provide sample data for the main table including `AOU`, `courseAdmission` and `courseOfStudy` since these are the most important. Probably, five or six samples are expected to be shared with us by 8th Aug, and the rest will be the next week.


### 2. Loan Data: `SA-HELP` and `OS-HELP`

- Both `SA-HELP` and `OS-HELP` tables represent different types of loan data. Based on our understanding, the same student can receive both types of loans. Can you confirm this? 

    > Yes, for the different loan, it stands for the different help from the government. Students could be received a different loan across different reference year. 

    > However, Ziang doesn't think they will receive the different type of loan in the same semester. But if they apply for the oversea course, they will definitely receive the OS help just for that particular semester. The students will receive different type of the loan and the different reference here at the different semester.  

- We also observed that both tables use `UID21_StudentLoansResKey` as a unique identifier. 

    - Would it be acceptable to have a Student Loans parent table with these two tables as child tables?

        > Yes, for these two for the loan you can combine in the one majority table, but it will be good if you can add a new column to save the loans type. 

    - Additionally, could you explain what the Invalidated_Flag field in the `SA-HELP` table indicates? 

        > Based on Ziang’s understanding, the loan will be assigned for the students. Once they enroll a particular unit, they will receive the loan from the government, but once they withdraw. The unit before the census day, which means they will get the full amount returned back to the  student's account. In this case, this loan will be invalidated. So this amount will be returned back to the government. So this will be the flag like to check this loan is available or not. Ziang will send more accurate explanation later on 
 

### 3. HEP vs Undetermined Student Data 

- We noticed duplicate sets of tables for two states: 
    - HEP Students vs Undetermined Students 
    - HEP Student Citizenships vs Undetermined Student Citizenships 
    - HEP Student Disabilities vs Undetermined Student Disabilities 
 
- They contain similar fields and use the same key columns. Could you clarify: 
    - What do these two states represent? (e.g., confirmed/validated data vs not yet validated or failed submission data?) 
    - Is the Undetermined data a subset of HEP Student data? 
    - Would it be acceptable to combine them into a single table with a Status column, or should they remain separate? 

        > For these three undetermined tables, Ziang didn’t think they are important and he would check it with Larsa 


### 4. `HEP_Units-AOUs` Table

- The `HEP_units-AOUs` table seems to include both Unit Enrolment (UE) details and Academic Organisational Unit (AOU) details. 

    - Could you explain the purpose of this table? Is it a merged table? 

        > For the AOU it reflects for the units enrollment on the unit. So once you enroll the unit or withdraw the unit or you complete this unit, it will directly reflect on the AOU table. <br>
And for some units it could be enrolled for the different courses<br>
Like just example for the machine learning unit, it could be enrolled for the master of the IT students. They have the IT like master of the IT course code and this unit could also be enrolled by the students from Master of Business Analysis. In this case we have another course code. 

    - Which field uniquely identifies each record? 
        > studentID, CourseCode, unitCode and unitCensusDate 

    - Would it be okay to split this data into two separate tables (one for UE and one for AOU)? 
        > Not mentioned 
 
    - We also noticed multiple `HEP_units-AOUs` tables for different years. 

        - Do we need to keep these as separate tables by year, or can we merge them into one table with a Year field? 

            > It’s perfect to combine all the year's data in one table and create a new new column to record for each reporting year <br>
One more requirement for AOU, since it could be changed, updated across different months. So, Ziang hoped we can keep a column for the updating month in the form of timestamp 

    - Regarding the timestamp, do we have to add a timestamp column for each of the tables we create or just for the AOU or unit table? 

        > In this moment, we may just need the timestamp for the AOU table and the students table, because once the students update for the citizenship, they may apply for the different type of the students loan. So it would be good for us to find out the particular time of the updating.   


### 5. Basis for Admission vs Course Admission 

- When reviewing the Basis for Admission and Course Admission tables, we noticed that, except for `UID17_BasisForAdmissionResKey` and `E327_BasisForAdmissionCode`, all other fields in Basis for Admission also appear in Course Admission. 

    - Why are these maintained as separate tables? 

        > Basis for the admission is more like how you received your offer. it's more like the offer admission. It will record for the different type of the basis of the admission for your offer, but for the course admission it will reflect on the status of your enrolled course. 

    - Can a student’s admission involve multiple eligibility factors? <br>
(For example, can one Course Admission record → can have one or more Basis For Admission records.) 

        > Yes, in the course admission there may have the multi record for the same students like they may enroll in the bachelor degree. So there will be one record for the students enrolled in the bachelor degree and once they continue the academic in the UW. There we have one more record for the bachelor or for the master degree or the PhD degree. 


### 6. Provider Information 

- We noticed that there is no Provider table. Is this because the only provider in this project is UWA? 
    > Yes, the the provider code will be 1055 

- What are the possible values for E781_ProviderType? 

    > it's the higher education provider (HEP) 

    > Ziang didn’t think the provider code and the provider type saved in the table are needed. You can just remove these two columns.   

 

 

Are there HEP-equivalent tables in TCSI for other categories as well? 
Not mentioned 

Follow-up questions: 

How to bulid relationships between specialization and other table? 

there's a relationship between courseAdmission table and courseSpecialization 

Other suggestions on isolated table shown in the diagram? 

EixtAward ->courseAdmission 

 

Create a new table for the HDR students extracted from students table to build a relationship with RTP scholarship and RTP stipend since only HDR student can have these qualifications 

At this moment, the students ID, course code, the unit code and the census date are important, among those censusDate is the most crucial field.  So the censusDate should work as a primary key when you define in the AOU table. 

 

UE table has a column named UEE 30 E 384 which is like amount charged. And then there's also another column name which starts with AOU name E 384 and aren't charged. So what's the difference? Like what? What's the purpose of these two? Like what's the difference between them? 

UE is unit enrollment, which is more of a class you attend. AOU reflects an academic responsible organization unit which is more of school or the faculty. Since for some unit, it could take the responsibility. School like some units could be the unit of business law, it could be responsible for 50% of the business school and 50% of the law school. So in this case the AOU amount should be split based on the proportion of the responsibility organization unit. Just keep everything in a single table. 

 

### 7. Field Clarifications 

- `E313_StudentIdentificationCode` – Is this the student ID assigned by the university? 

    > Yes, it is shown on the student card

- `E307_CourseCode` – Is this the course code assigned by the university (e.g., CITS5432)? 

    > Yes 

    > More thing you need to notice is that normally it’s comprised of 5 digits but in this table there will be 6 digit with the version number in the end which means once the department decided to do some modification on this, they will release a new. 

- How to define HDR students? 

    > Students whose courseType’s value is 02 or 03 
 

### 8. Database Structure 

- Should we structure the database exactly as the TCSI database? 

- Should we add a timestamp column to each of the tables? 

- Do we need to keep the element code in the field name or just keep the field name by itself? 

 

### 9. Involved programming language 


----------------------------------------------------------------------- 


1. Current Workflow & Objectives 

    - Can you briefly walk us through your current process for managing and analysing the student data? 

    - What challenges or pain points are you currently facing with the existing process? 

    - What are the main goals of building this new database? (E.g., easier reporting, audit tracking, improved data quality?) 


2. Data Scope and Usage 

    - Out of all the datasets you shared, which tables and fields are critical for your analysis needs? 

    - Do you require us to include all available data, or can we scope it down based on relevance? 

    - What types of analysis or reports do you frequently run (or plan to run) using this data? 


3. Historical Data Preservation 

    - Which fields (if any) need to have their history tracked? (e.g., student address, course enrolments?) 

    Do you want to: 

    - Store both past and current values in the same table (with a "Current/History" flag and timestamp)? Or use a separate audit table to track changes? 

    - How important is it to you to query historical values during analysis? Or is the current value sufficient for most use cases? 


4. Data Updates and Change Handling 

    - Which fields are expected to change over time (e.g., address, course status)? 

    - When we receive monthly files, do they: 

    - Contain only new or updated records? 

    - Or include a full dataset up to the current month (i.e., all records repeated each time)? 

    Example: If there were 100 students in January, and in February 10 new students + 5 updated, will February’s file contain 15 records or all 110? 
 

5. Monthly Data Volume 

    - What is the approximate size of a typical monthly data file? 

    - What is the expected data growth rate (monthly or per semester)? 


6. Handling Missing or Blank Values 

    - If a new dataset contains blank fields (e.g., missing address) for an existing record, should we: 

    - Overwrite the existing value with a blank? 

    - Or keep the previously stored value? 

 

7. Data Quality and Pre-processing 

    - Are there any known data quality issues in your current datasets? <br>
Missing values? <br>
Inconsistent formatting? <br>
Duplicate records? 

    - Do you expect us to perform data preprocessing (e.g., format cleaning, validations)? 

    - Should we strictly validate all data types (e.g., same field having different types across files)? <br>
If an error occurs during validation: <br>
Should the entire batch be rejected with an error message? <br>
Skip and log only the affected records? 

 

 