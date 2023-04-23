# DOCUMENTATION FOR BIRTHDAY API
# Table of content
* #### [Overview](#Overview)
* #### [Years Endpoint](#Years-Endpoint)
* #### [Months Endpoint](#Month-Endpoint)
* #### [Days Endpoint](#Days-Endpoint)
| Request | Parameter | Query
--- | --- | ---
| Base URL | https://birthday-fy36.onrender.com/api/v1/ | none
| years | https://birthday-fy36.onrender.com/api/v1/years | https://birthday-fy36.onrender.com/api/v1/years?min=2005
| months | https://birthday-fy36.onrender.com/api/v1/months | none
| days | https://birthday-fy36.onrender.com/api/v1/days | none
# Overview
The free birthday API is to help frontend developer who need to dynamically extract and collect years or months or days, or collect birthdate of users perform the task as seamless and clean as possible.

# API ENDPOINTS
### [https://birthday-fy36.onrender.com/api/v1/](https://birthday-fy36.onrender.com/api/v1/)
# Years Endpoint
### [https://birthday-fy36.onrender.com/api/v1/years](https://birthday-fy36.onrender.com/api/v1/years)
This endpoint will return years between 1900-2023
## Adding Query to Year endpoint
if you want to filter the years return, take for instance you only want years between 1900 - 2005, the endpoint takes a _**min**_ query that looks like this
### [https://birthday-fy36.onrender.com/api/v1/years?min=2005](https://birthday-fy36.onrender.com/api/v1/years?min=2005)
This query will return years between 1900-2005.
Basically, the _**min**_ parameter equals to where you want the query result to end.

# Month Endpoint
### [https://birthday-fy36.onrender.com/api/v1/months](https://birthday-fy36.onrender.com/api/v1/months)
This end point will return data in this format
### month: fullname of the month,
### monthShortened: abbreviation for the month,
### monthIndex: number for the month, e.g 1 for january, 2 for february;
NOTE: this endpoint takes no query

# Days Endpoint
### [https://birthday-fy36.onrender.com/api/v1/days](https://birthday-fy36.onrender.com/api/v1/days)
This endpoint will returns numbers from 1-31;

# Examples
##### `npm install axios`
`import axios from axios`

##### `async function fetchYears(min){`
##### `const response = await axios.get(`https://birthday-fy36.onrender.com/api/v1/years?min=${min}`)`
##### `return response.data`
##### `}`

# Summary
_This birthday API allows you to easy access to years from 1900-2023, 12 months in a year with both index and abbreviation and days from 1-31._