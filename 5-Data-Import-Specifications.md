Some plugins allow you to import data with CSV files and setup crons to automatically import the data.

Fields must be enclosed in double quotes and separated with commas. If you are creating the CSV in Microsoft Excel or a similar program this will almost certainly be done automatically, however if you are using a script to generate the CSV file manually, you will need to ensure that this is done, E.g. “col1”,”col2”,”col3”, etc…

If a field is Optional, the column must still exist in the CSV, it just means it doesn’t need to have any data in it.

**Note: Data Import is not the same as an MIS connection.**

## 5.1 Attendance

| Field           	| Data Type    	| Required/Optional 	| Example     	| Notes                                                                                                                                                                                           	|
|-----------------	|--------------	|-------------------	|-------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| username        	| Alphanumeric 	| Required          	| 12345       	| This must match either a "username" or "idnumber" of a user, depending on which field you choose in your data settings                                                                          	|
| type            	| Alphanumeric 	| Required          	| Attendance  	| This must match one of the "Types" as defined in your Attendance settings                                                                                                                       	|
| period          	| Alphanumeric 	| Required          	| Last 7 Days 	| This must match one of the "Periods" as defined in your Attendance settings                                                                                                                     	|
| courseshortname 	| Alphanumeric 	| Required          	| X101_18     	| If set, this must match either the "shortname" or "idnumber" of a course, depending on which field you choose in your data settings. If blank, the import will assume this is an Overall record 	|
| value           	| Int          	| Required          	| 75          	| This is the value you are setting                                                                                                                                                               	|



