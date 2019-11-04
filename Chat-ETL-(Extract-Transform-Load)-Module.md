**Chat ETL (Extract-Transform-Load) Module**  
<br/>
This is a batch program which will extract chatbot conversation logs, do some data cleansing and reformatting ready for student database load. This batch program can run multiple times a day.  

**step0_Stack Driver Extract Processing**
* arisa-c7bb8
* storage.googleapis.com/arisa-c7bb8.appspot.com
* gcloud logging read "projects/arisa-c7bb8/logs/dialogflow_agent" --format json > stack_driver_extract.json


**step1_lead_preprocessor.py**
*  This reads the Stackdriver logs then inserts unique records to chatlogs and per session id in chatlogs_session_ids tables respectively.

**step2_lead_ingestion.py**
*  This reads the chatlogs_session_ids table, then get all related rows from chatlogs table then insert a single aggregated row to leads table. 

**step3_report_generation.py**
*  This reads the leads table where report_extracted_flag = 'N', then reads the course and institute tables and performs some fuzzy search. Report is then generated and piped to 'report.txt'. 

**step4_report_distribution.py**
*  This reads the 'report.txt' from step 3 and split the 'report.txt' into separately deliverable reports (ie. *.report).

**step5_report_renaming.py**
*  This just renames all separately deliverable reports from step 4 above to a compressed session id naming convention.




