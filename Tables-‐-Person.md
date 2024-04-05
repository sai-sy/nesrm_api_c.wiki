The Person table is the most basic unit entity in the database. All other tables are based on how they relate to "person"s 

# API
## /person/:UUID
Provide a UUID and a JSON of person data will be returned

## Columns
### uuid
type: uuid
### givenname
type: text
### surname
type: text
### birthdate
type: date (YYYY-MM-DD)
### deceased
type: date (YYYY-MM-DD)
### bio_mother_uuid
type: text
### bio_father_uuid
type: text
### linkedin_link
type: text
