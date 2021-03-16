

# AfyaMojaAPI

The AfyaMoja API is meant to allow the mobile application to connect to the SIL API through the staging platform that also stores USSD data.

The API uses Bearer token for authentication The phone number is also shared with each request for validation purposes, the pattern is checked to make sure it is a valid Kenyan number.

Given that the API is connecting to the SIL API, there is a delay in the response time on certain endpoints. At max the response should not exceed 10 secs.

client
POST

### registration
/registration

To register enter the parameters requested in the json body, the id will be validated to ensure it is numeric phone_number will check for regex with the country code as Kenya gender will only allow male | female dob will be of the format Y-m-d and older than 18yrs

For testing purposes use the following pins demo:9814, live:1859

`{
     "first_name": "Ron",
     "last_name": "Otieno",
     "id_number": "28845050",
     "phonenumber": "+254723714029",
     "gender": "male",
    "dob": "1990-01-01"
}`

POST

### login
/login

To log in, you are required to pass a kenyan phone_number with a pin that is 4 digits.
BODY raw

`{
    "phonenumber": "+254723714029",
    "pin": 6523
 }`

POST

### reset_pin
/reset_pin

To reset you pin , you will be required to send your phone number and the id number of the user. This will be validated from the server side and an SMS sent to the number if the details match
BODY raw

`{ 
    "phonenumber": "+254723714029",
    "id_number": 28845050`
`}`

POST

### change_pin
/change_pin

The validation for the pin confirms if the phone number and the id number are linked. The current and new pin must be between 3 and 5 digits.
BODY raw

`{
    "phonenumber": "+254723714029",
    "id_number": 28845050,
    "current_pin": 3158,
    "new_pin": 3242
 }`

POST

### add_dependent
/add_dependent

For the dependent you are required to input their details which include first and last name (max 25 characters each), gender (male | female), relationship which is limited to child and spouse, date of birth in the format Y-m-d, msisdn which is the phone number for the spouse and id number of the spouse. The msisdn and id_number field is null unless the relationship is set to spouse.

BODY raw

`{
    "first_name": "Sam",
    "last_name": "Onyango",
    "phonenumber": "+254723714029",
    "gender": "male",
    "dob": "2018-01-01",
    "relationship": "child"
 }`

POST

### delete_dependent
/delete_dependent

To remove a dependent enter the names as registered, if there is a typo the dependent will not be removed.

BODY raw

`{
    "first_name": "Sam",
    "last_name": "Onyango"
 }`

POST

### dependents
/dependents

BODY raw

`{ 
    "phonenumber": "+254723714029"
 }`

POST

### last_visit
/last_visit

BODY raw

`{ 
    "phonenumber": "+254723714029"
 }`

POST

### share_records
/share_records

The provider code will be given at the facility The scope can either be 1 : complete profile or 2 : last 5 visits

BODY raw

`{
    "phonenumber": "+254723714029",
    "provider": "1",
    "scope": "1"
 }`

POST

### full_history
/full_history

BODY raw

`{ 
    "phonenumber": "+254723714029"
 }`

POST

### patient_profile
/patient_profile

BODY raw

`{ 
    "phonenumber": "+254723714029"
 }`


POST

### forget_patient
/forget_patient

BODY raw

`{ 
    "phonenumber": "+254723714029"
 }`