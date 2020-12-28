# Adding multiple conditions

Rules can have more than one condition and all conditions need to be fulfilled in order for the rule to be considered as "achieved".

In this example we have 3 actions available and an award. The conditions needed to earn the award are:

- Have more than 123 points.
- Read at least 4 documents.
- Add at least 19 comments.

The actions available are (see definition below):

- Read a document.
- Add a comment.
- Watch an onboarding video.

Please note that Reading a document doesn't give you any points. So those reads won't count towards the goal of having 423 points but only for the `Read at least 4 documents` goal.

Conversely the action "Add a comment" gives you 1 point so every activity that includes the "Add comment" action will count both towards the 19 comments and will add 1 point needed for the 123 points goal.

The reward:

```
      mutation {
        createReward (
          input: {
            name: "Master of all things"
            category: "level"
            description: "Only Chuck Norris has done more work than you."
            imageUrl: "https://www.master.com/badge.svg"
          }
        ) {
          reward {
            id
          }
          errors
        }
      }
```

The actions: 

```
      mutation {
        createAction (
          name: "read a document"
          value: 0
        ) {
          action #{result_info}
          errors
        }
      }

      mutation {
        createAction (
          name: "add a comment"
          value: 1
        ) {
          action #{result_info}
          errors
        }
      }

      mutation {
        createAction (
          name: "view onboarding videos"
          value: 5
        ) {
          action #{result_info}
          errors
        }
      }
```

The rule

```
      mutation {
        createRule (
          rewardId: "23423-432-432-432432"
          
        ) {
          rule {
            id
          }
          errors
        }
      }
```

The conditions:

```
      mutation {
        createCondition (
          ruleId: "555-55-55-5555"
          operation: "points"
          expression: "gte"
          value: 123
        ) {
          condition {
            id
          }
          errors
        }
      }

      mutation {
        createCondition (
          ruleId: "ruleID"
          actionId: "readDocumentID"
          operation: "counter"
          expression: "gte"
          value: 4
        ) {
          condition {
            id
          }
          errors
        }
      }

      mutation {
        createCondition (
          ruleId: "ruleID"
          actionId: "addCommentActionID"
          operation: "counter"
          expression: "gte"
          value: 19
        ) {
          condition {
            id
          }
          errors
        }
      }
```

The user will earn points when activities are submited. Example of activity:

```
      mutation {
        createActivity (
          receiverId: "userID"
          actionId: "addACommentActivityID"
        ) {
          activity {
            id
          }
          errors
        }
      }
```