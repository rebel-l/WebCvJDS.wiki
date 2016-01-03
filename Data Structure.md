# Data Structure
It is always good to know which data we store and how it ist organized. The following tables shows you the attributes and their possible values.

## Main Structure
|	Attribute				|	Type	|	Description	|
| ------------------------- | --------- | ------------- |
|   job_id					|	string	|				|
|	from_date				|	date	|				|
|	to_date					|	date	|				|
|	company_name			|	string	|				|
|	last_job_title			|	string	|				|
|	last_job_description	|	string	|				|
|	job_list				|	array	|				|

## Job List Structure
|	Attribute		|	Type	|	Description	|
| ----------------- | --------- | ------------- |
|   sub_job_id		|	string	|				|
|	from_date		|	date	|				|
|	to_date			|	date	|				|
|	job_title		|	string	|				|
|	job_description	|	string	|				|

# Database Engine
It is possible that your job title changes during your career at one company. Therefore it is possible to have several sub entries for one company.
This structure suits best for a document based database such as [mongoDb](https://www.mongodb.org/). mongoDB is a NoSQL databse which has no strict data definition inside. But it is good to have one, so it will be done by software.
