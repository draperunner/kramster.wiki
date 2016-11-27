> [Wiki](Home) ▸ [[API Reference]] ▸ **List API**

The List API returns simple arrays of values, like names of schools, courses or exams.

__Table of Contents:__
* [Endpoints](#endpoints)
* [Query Parameters](#query-parameters)
* [Response](#response)
* [Examples](#examples)

#### Endpoints

| Endpoint       | Returns an array of all...
| ---------------|:------------
| `GET https://kramster.it/api/list/schools` | Distinct school names.
| `GET https://kramster.it/api/list/courses` | Distinct course names.
| `GET https://kramster.it/api/list/courses/:school` | Course names at a given school.
| `GET https://kramster.it/api/list/exams` | Distinct names of exams.
| `GET https://kramster.it/api/list/exams/:school` | Distinct names of the exams at a given school.
| `GET https://kramster.it/api/list/exams/:school/:course` | Names of the exams for a given course at a given school.

#### Query Parameters
| Key   | Allowed values   | Default value/behavior (if omitted) | Description
| ------|:-----------------|:------------------------------------|:---------------------------------------------------------
| short | `true`, `false`  | `false`                             | Whether to return the full names (false) or the abbreviations (true). Not available for exam names, which don't have abbreviations.
| sort  | `alphabetically` | `alphabetically` | Sort the result. Put a - before for descending order: `-alphabetically`.

#### Response
The response is an array of strings:
```javascript
[String]
```

### Examples
Return all existing schools  
[https://kramster.it/api/list/schools](https://kramster.it/api/list/schools)  
```curl 'https://kramster.it/api/list/schools'```

Return all courses at NTNU:  
[https://kramster.it/api/list/courses/ntnu](https://kramster.it/api/list/courses/ntnu)  
```curl 'https://kramster.it/api/list/courses/ntnu'```

Return all exams for the course TDT4136 at NTNU:  
[https://kramster.it/api/list/exams/ntnu/tdt4136](https://kramster.it/api/list/exams/ntnu/tdt4136)  
```curl 'https://kramster.it/api/list/exams/ntnu/tdt4136'```