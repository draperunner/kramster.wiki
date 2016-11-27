> [Wiki](Home) ▸ [[API Reference]] ▸ **Reports API**

When a user finishes an exam on Kramster, the results are saved as a Report.

__Table of Contents:__
* [Endpoints](#endpoints)
* [Query Parameters](#query-parameters)
* [Response](#response)
* [Examples](#examples)

#### Endpoints
| Endpoint       | Returns reports for...
| ---------------|:------------
| `GET https://kramster.it/api/reports` | All schools and courses.
| `GET https://kramster.it/api/reports/:school` | A given school. School parameter can either be a full school name or an abbreviation.
| `GET https://kramster.it/api/reports/:school/:course` | A given course at a given school. Course parameter can either be a full course name or a course code.
| `GET https://kramster.it/api/reports/:school/:course/:exam` | A specific exam for a given course at a given school. Full name of exam must be given.

PS! In addition to a valid exam name, the `:exam` parameter can also be `random` or `all`.

#### Query Parameters
The above endpoints can be given the following query parameters:

| Key       | Allowed values               | Default value/behavior (if omitted) | Description                                      
| ----------|:-----------------------------|:---------------------------|:---------------------------------------------------------
| mode      | `tf`, `mc`                   | `tf,mc`                | Returns reports from True/False (tf) exams only, Multiple Choice (mc) only, or both.
| after     | A timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` | No limitations | Returns reports created after this time.
| before     | A timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` | No limitations | Returns reports created before this time.
| sort      | `created`, `score`, `numQuestions`, `percentage`, `grade` | `created` (chronologically) | Sort the result by one or more fields separated by commas. Put a - before a field for descending order.
| limit     | An integer >= 0 | No limitations | Number of returned exams will not exceed this number.
| score      | A number. Prepend `<` or `>` for range check. Separate with comma for interval, i.e. `>8,<12`. | No limitations | Return only reports with score less than, greater than or equal to this integer.
| numQuestions | A number. Prepend `<` or `>` for range check. Separate with comma for interval, i.e. `>8,<12`. | No limitations | Return only reports with a number of questions in given interval.
| percentage | A number. Prepend `<` or `>` for range check. Separate with comma for interval, i.e. `>8,<12`.  | No limitations | Return only reports with a number of questions in given interval.
| grade | A letter grade. Prepend `<` or `>` for range check. Separate with comma for interval, i.e. `>D,<A`.  | No limitations | Return only reports with a grade in given interval. Case-insensitive.

#### Response
The response from asking the Reports API will be in form of the following JSON object we'll call **Report**:

```javascript
{
    _id: ObjectId,
    exam: {
        school: String,
        course: String,
        name: String
    },
    createdAt: String // ISO 8601-formatted timestamp with timezone offset.
    score: Number,
    numQuestions: Number,
    percentage: Number,
    grade: String
}
```

#### Examples
Return all reports for The Norwegian University of Science and Technology (NTNU):  
[https://kramster.it/api/reports/ntnu](https://kramster.it/api/reports/ntnu)  
```curl 'https://kramster.it/api/reports/ntnu'``` 

Return the top ten reports for any exam:  
[https://kramster.it/api/reports?sort=-percentage&limit=10](https://kramster.it/api/reports?sort=-percentage&limit=10)  
```curl 'https://kramster.it/api/reports?sort=-percentage&limit=10'```

Return the best report for course TDT4136 at NTNU in 2016 (Norwegian time):  
[https://kramster.it/api/reports/ntnu/tdt4136?sort=-percentage&limit=1&before=2017-01-01&after=2015-12-31](https://kramster.it/api/reports/ntnu/tdt4136?sort=-percentage&limit=1&before=2017-01-01&after=2015-12-31)  
```curl 'https://kramster.it/api/reports/ntnu/tdt4136?sort=-percentage&limit=1&before=2017-01-01&after=2015-12-31'```
