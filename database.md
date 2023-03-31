##### **Person**
relations
- belongs_to address
- belongs_to job
- belongs_to_many person as relation

fields
- first_name
- last_name
- date_of_birth

##### **Address**
relations
- has_many person
- has_many job

fields
- street
- number
- postcode

##### **Job**
relations
- has_one person
- belongs_to address
- belongs_to company

fields
- name
- salary

##### **JobType**
relations
- has_many job

fields
- name

##### **Company**
relations
- has_many person
- has_many job
- belongs_to person as boss

fields
- name

