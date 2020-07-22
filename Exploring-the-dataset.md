# Commands for exploring the dataset
`pip` To install necessary dependencies and prepare the environment\
`password` _neuromatch.academy.class.2020_\
`import datajoint as dj` Data Joint imported as dj
### Available schemas to us :
`dj.list_schemas()` 
1. `ibl_acquisition`: information about experimental sessions
1. `ibl_action`: information about performed surgeries
1. `ibl_analyses_behavior`: Computed analysis results on the behavioural data
1. `ibl_behavior` - trial information of the task
1. `ibl_data`: information pertaining to underlying data resource handling
1. `ibl_ephys`
1. `ibl_reference`: general information about labs, users and projects 
1. `ibl_storage`
1. `ibl_subject`: information about the experiment subject including housing and genetics 

### Diagrams giving sub-branches of various schemas
`dj.Diagram(schema)` Enter the name of the schema,you wish to get the diagram of.You can also combine diagrams using `+` between diagrams of different schemas and tables

### Description of all the attributes of a specific sub-schema
`schema.table.describe()`

### Queries and retrieving subsets of data
* `schema.table()` Simply gives all entries of the table in the schema
* restrict table by string\
`subject.Subject & 'subject_nickname="IBL-T1"'`\
restrict by a dictionary\
`subject.Subject & {'subject_uuid': 'cff66dc1-765e-4e04-abef-92de05bf4f19'}`\
* Conditional operators in query\
`subject.Subject & 'subject_birth_date > "2019-01-01"'`\
`subject.Subject & 'subject_birth_date between "2019-01-01" and "2019-04-01"'`
* Query on multiple attributes\
`subject.Subject & 'subject_birth_date > "2019-01-01"' & 'sex="M"'`
* Adding queries using `&` and substracting as below\
`subject.Subject - subject.Death`
* Every valid combination of entries across two tables
`subject.Subject * acquisition.Session`

### Projection `.proj()` focus on attributes of interest
* All key attributes\
`subject.Subject.proj()`
* Specific attributes\
`subject.Subject.proj('subject_birth_date', 'sex')`
* To rename attributes\
`subject.Subject.proj('sex', dob='subject_birth_date')`
* Computing new fields based on existing attributes\
`sessions_with_date = acquisition.Session.proj(session_date='DATE(session_start_time)')`
* New fields with restriction
`acquisition.Session.proj(session_time='TIME(session_start_time)') & 'session_time > "15:00:00"'`

### Aggregation `.aggr()` 
Group one or more entries based on shared attributes, and perform computations within each grouping\
`num_session = (subject.Subject.aggr(acquisition.Session, 'subject_nickname', n='count(*)'))`



