> [Wiki](Home) ▸ [[API Reference]] ▸ **Stats API**

Accumulated statistics for one or multiple exams based on reports.

__Table of Contents:__
* [Endpoints](#endpoints)
* [Query Parameters](#query-parameters)
* [Response](#response)
* [Examples](#examples)

#### Endpoints
| Endpoint       | Returns stats for...
| ---------------|:------------
| `GET https://kramster.it/api/stats` | All schools and courses.
| `GET https://kramster.it/api/stats/:school` | A given school. School parameter can either be a full school name or an abbreviation.
| `GET https://kramster.it/api/stats/:school/:course` | A given course at a given school. Course parameter can either be a full course name or a course code.
| `GET https://kramster.it/api/stats/:school/:course/:exam` | A specific exam for a given course at a given school. Full name of exam must be given.
| `GET https://kramster.it/api/stats/:school/:course/random` | Quizzes where a number of random questions were picked from the course. (One of the "random" buttons were clicked.)
| `GET https://kramster.it/api/stats/:school/:course/all` | Quizzes where all the questions from the course were given. (The "all" button was clicked.)

#### Query Parameters
| Key   | Allowed values   | Default value/behavior (if omitted) | Description
| ------|:-----------------|:------------------------------------|:---------------------------------------------------------
| numQuestions | An integer. | No limitations | Return stats for reports with this number of questions.

#### Response
The response from asking the Stats API will be in form of the following JSON object we'll call **Stats**:

```javascript
{
    numReports: Number,
    grades: {
        A: Number,
        B: Number,
        C: Number,
        D: Number,
        E: Number,
        F: Number
    },
    totalScore: Number,
    averageScore: Number
}
```

#### Examples
Return stats for NTNU:  
[https://kramster.it/api/stats/ntnu/](https://kramster.it/api/stats/ntnu)

Return stats for course TDT4136 at NTNU:  
[https://kramster.it/api/stats/ntnu/tdt4136](https://kramster.it/api/stats/ntnu/tdt4136)
