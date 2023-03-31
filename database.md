**Person**
- belongs_to address
- belongs_to job
- belongs_to_many person as relation

. first_name
. last_name
. date_of_birth

**Address**
- has_many person
- has_many job

. street
. number
. postcode

**Job**
- has_one person
- belongs_to job
- belongs_to address
- belongs_to company

. name
. salary

**JobType**
- has_many job

. name

**Company**
- has_many person
- has_many job
- belongs_to person as boss

. name

