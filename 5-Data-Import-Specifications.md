Some plugins allow you to import data with CSV files and setup crons to automatically import the data.

Fields must be enclosed in double quotes and separated with commas. If you are creating the CSV in Microsoft Excel or a similar program this will almost certainly be done automatically, however if you are using a script to generate the CSV file manually, you will need to ensure that this is done, E.g. “col1”,”col2”,”col3”, etc…

If a field is Optional, the column must still exist in the CSV, it just means it doesn’t need to have any data in it.

**Note: Data Import is not the same as an MIS connection. Specifications for MIS connections will be shown on the relevant MIS configuration screen inside the ELBP.**

## 5.1 Attendance

| Field           	| Data Type    	| Required/Optional 	| Example     	| Notes                                                                                                                                                                                           	|
|-----------------	|--------------	|-------------------	|-------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| username       	| Alphanumeric 	| Required          	| 12345       	| This must match either a "username" or "idnumber" of a user, depending on which field you choose in your data settings                                                                          	|
| type            	| Alphanumeric 	| Required          	| Attendance  	| This must match one of the "Types" as defined in your Attendance settings                                                                                                                       	|
| period          	| Alphanumeric 	| Required          	| Last 7 Days 	| This must match one of the "Periods" as defined in your Attendance settings                                                                                                                     	|
| courseshortname 	| Alphanumeric 	| Required          	| X101_18     	| If set, this must match either the "shortname" or "idnumber" of a course, depending on which field you choose in your data settings. If blank, the import will assume this is an Overall record 	|
| value           	| Int          	| Required          	| 75          	| This is the value you are setting                                                                                                                                                               	|


## 5.2 Register

| Field            	| Data Type    	| Required/Optional 	| Example    	| Notes                                                                                                                                                                                           	|
|------------------	|--------------	|-------------------	|------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| username         	| Alphanumeric 	| Required          	| 12345      	| This must match either a "username" or "idnumber" of a user, depending on which field you choose in your data settings                                                                          	|
| courseshortname  	| Alphanumeric 	| Required          	| X101_18    	| If set, this must match either the "shortname" or "idnumber" of a course, depending on which field you choose in your data settings. If blank, the record will not be linked to a Moodle course 	|
| eventcode        	| Alphanumeric 	| Required          	| ABC/123    	| This is a unique code for this register event (this lesson, on this day, at this time). This will probably come from your external Timetabling system                                           	|
| eventdescription 	| Alphanumeric 	| Optional          	| A2 English 	| This is the simple title of the event                                                                                                                                                           	|
| dayname          	| Alpha        	| Required          	| Wednesday  	| This is the full name of the day                                                                                                                                                                	|
| daynumber        	| Int (1)      	| Required          	| 3          	| This is the number of the day, where Monday = 1, Tuesday = 2, etc...                                                                                                                            	|
| starttime(hhmm)  	| Int (4)      	| Required          	| 0900       	| This is the 24-hour time that the lesson starts                                                                                                                                                 	|
| endtime(hhmm)    	| Int (4)      	| Required          	| 1130       	| This is the 24-hour time that the lesson ends                                                                                                                                                   	|
| weeknumber       	| Int (1-2)    	| Required          	| 13         	| This is the week number, as defined in your Register settings                                                                                                                                   	|
| value            	| Alphanumeric 	| Required          	| /          	| This is the value you are setting for this Register record                                                                                                                                      	|


## 5.3 Timetable

| Field               	| Data Type    	| Required/Optional 	| Example           	| Notes                                                                                                                                                                                           	|
|---------------------	|--------------	|-------------------	|-------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| username            	| Alphanumeric 	| Required          	| 12345             	| This must match either a "username" or "idnumber" of a user, depending on which field you choose in your data settings                                                                          	|
| courseshortname     	| Alphanumeric 	| Required          	| X101_18           	| If set, this must match either the "shortname" or "idnumber" of a course, depending on which field you choose in your data settings. If blank, the record will not be linked to a Moodle course 	|
| description         	| Alphanumeric 	| Optional          	| A2 English        	| This is the simple title of the event                                                                                                                                                           	|
| startdate(yyyymmdd) 	| Int (8)      	| Required          	| 20180725          	| This is the start date of the lesson in the format YYYYMMDD                                                                                                                                     	|
| enddate(yyyymmdd)   	| Int (8)      	| Required          	| 20190627          	| This is the end date of the lesson in the format YYYYMMDD                                                                                                                                       	|
| starttime(hhmm)     	| Int (4)      	| Required          	| 0900              	| This is the 24-hour time that the lesson starts                                                                                                                                                 	|
| endtime(hhmm)       	| Int (4)      	| Required          	| 1130              	| This is the 24-hour time that the lesson ends                                                                                                                                                   	|
| daynumber           	| Int (1)      	| Required          	| 3                 	| This is the number of the day, where Monday = 1, Tuesday = 2, etc...                                                                                                                            	|
| staff               	| Alphanumeric 	| Optional          	| HK, JW, Dan Smith 	| This is the staff who teach this lesson, in whatever format you want                                                                                                                            	|
| room                	| Alphanumeric 	| Optional          	| A16               	| This is the room name/code the lesson will be taking place in                                                                                                                                   	|


## 5.4 Student Profile

| Field    	| Data Type    	| Required/Optional 	| Example    	| Notes                                                                                                                  	|
|----------	|--------------	|-------------------	|------------	|------------------------------------------------------------------------------------------------------------------------	|
| username 	| Alphanumeric 	| Required          	| 12345      	| This must match either a "username" or "idnumber" of a user, depending on which field you choose in your data settings 	|
| field    	| Alphanumeric 	| Required          	| dob        	| This must match the "Field Name" of one of the Profile Fields, as defined in your Student Profile settings             	|
| value    	| Alphanumeric 	| Required          	| 13-04-1983 	| This is the value you are setting for thisfield                                                                        	|