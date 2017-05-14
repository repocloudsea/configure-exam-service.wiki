```json
{
  "createDate": "string",
  "createdBy": "string",
  "modifiedBy": "string",
  "modifiedDate": "string",
  "questionConfig": {
   "questionType":"MCQ",
   "questionsCount":2,
   "questions":[
      {
         "questionNum":1,
         "questionDescription":"this is 1st question?",
         "medias":[
            {

            }
         ],
         "questionChoices":[
            {
               "choiceNum":"a",
               "choiceDesc":"choice1",
               "media":[
                  {

                  }
               ]
            },
            {
               "choiceNum":"b",
               "choiceDesc":"choice2",
               "media":[
                  {

                  }
               ]
            }
         ],
         "answers":[
            {
               "answerKeys":[
                  "a"
               ],
               "answerDesc":"answer1",
               "answerLength":7,
               "answerExplanation":"This is the answer explanation"
            }
         ],
         "timeAlloted":2,
         "randomizeChoices":true,
         "weightage":5
      },
      {
         "questionNum":2,
         "questionDescription":"this is 2nd question?",
         "medias":[
            {

            }
         ],
         "questionChoices":[
            {
               "choiceNum":"a",
               "choiceDesc":"choice1",
               "media":[
                  {

                  }
               ]
            },
            {
               "choiceNum":"b",
               "choiceDesc":"choice2",
               "media":[
                  {

                  }
               ]
            }
         ],
         "answers":[
            {
               "answerKeys":[
                  "b"
               ],
               "answerDesc":"answer2",
               "answerLength":7,
               "answerExplanation":"This is the answer explanation"
            }
         ],
         "timeAlloted":2,
         "randomizeChoices":true,
         "weightage":5
      }
   ],
   "timeAlloted":5,
   "randomizeQuestion":false,
   "weightage":10
}
}
```