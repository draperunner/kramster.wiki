> [Wiki](Home) ▸ [[API Reference]] ▸ **Exams API**

An exam contains a bunch of questions and some meta data.

**PS! The Age of Computers exams (of TDT4160 Datamaskiner grunnkurs) are served with permission from Prof. Lasse Natvig from NTNU. You may not use these exams without permission from Natvig.**

__Table of Contents:__
* [Endpoints](#endpoints)
* [Query Parameters](#query-parameters)
* [Response](#response)
* [Examples](#examples)

#### Endpoints:
| Endpoint       | Returns exams for...
| ---------------|:------------
| `GET https://kramster.it/api/exams` | All schools and courses.
| `GET https://kramster.it/api/exams/:school` | A given school. School parameter can either be a full school name or an abbreviation.
| `GET https://kramster.it/api/exams/:school/:course` | A given course at a given school. Course parameter can either be a full course name or a course code.
| `GET https://kramster.it/api/exams/:school/:course/:name` | A specific exam for a given course at a given school. Full name of exam must be given.

#### Query Parameters
All above endpoints can be given the following query parameters:

| Key       | Allowed Values               | Default value/behavior (if omitted) | Description
| ----------|:-----------------------------|:---------------------------|:---------------------------------------------------------
| mode      | `tf`, `mc`                   | `tf,mc`                    | Returns True/False (tf) exams only, Multiple Choice (mc) only, or both.
| shuffle   | `q`, `a`, `mc`, `tf`, `none` | `mc`                       | Shuffles questions (`q`), their answers (`a`), or both (`q,a`). If `mc`, shuffling happens only if the exam has multiple choice questions. If `tf`, shuffling happens if the exam has only true/false questions.
| random    | `true`, `false`              | `false`                    | Picks a number of random questions (10, unless limit is set) from resulting set of exams. PS! See below for response.
| sort      | `created`, `name`, `school`, `course` | `created` (chronologically) | Sort the result by one or more fields separated by commas. Put a - before a field for descending order.
| limit     | An integer >= 0 | No limitations | Number of returned exams will not exceed this number. If random=true, this is the number of random questions to return.

#### Response
The response from asking the Exams API will be an array containing objects of the following form that we'll call **Exam**:

```javascript
[
    {
        _id: String,
        school: String,
        course: String,
        name: String,
        mode: String,
        questions: [{
            _id: String,
            question: String,
            options: [String],
            answers: [Number],
            explanation: String,
            history: [{
                givenAnswer: String,
                wasCorrect: Boolean
            }],
            stats: {
                totalAnswers: Number,
                totalCorrect: Number
            }
        }]
    },
    ...
]
```
The **answers** array will contain the indexes of the correct answers in the **options** array.
The questions might contain HTML. Images are base64 encoded and embedded in the question string as HTML img elements.
Mathematical equations are embedded as KaTeX equations.

PS! If the `random` parameter is set to true, the response will only contain an array of question objects:
```javascript
[
    _id: String,
    question: String,
    options: [String],
    answers: [Number],
    explanation: String,
    history: [{
        givenAnswer: String,
        wasCorrect: Boolean
    }],
    stats: {
        totalAnswers: Number,
        totalCorrect: Number
    },
    ...
]
```

#### Examples
Return all exams from The Norwegian University of Science and Technology (NTNU):  
[https://kramster.it/api/exams/ntnu](https://kramster.it/api/exams/ntnu)  
```curl 'https://kramster.it/api/exams/ntnu'```

Return True/False exams from The Norwegian University of Science and Technology (NTNU):  
[https://kramster.it/api/exams/ntnu?mode=tf](https://kramster.it/api/exams/ntnu?mode=tf)  
```curl 'https://kramster.it/api/exams/ntnu?mode=tf'```

Return 20 random questions from The Norwegian University of Science and Technology (NTNU):  
[https://kramster.it/api/exams/ntnu?random=true&limit=20](https://kramster.it/api/exams/ntnu?random=true&limit=20)  
```curl 'https://kramster.it/api/exams/ntnu?random=true&limit=20'```
