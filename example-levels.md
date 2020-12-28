# Adding levels

In this example we want to reward the user when they reach 875 points.

The reward:

```
      mutation {
        createReward (
          input: {
            name: "Level 3"
            category: "level"
            description: "You've reached Level 3. Pat yourself in the back."
          }
        ) {
          reward {
            id
          }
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

The condition:

```
      mutation {
        createCondition (
          ruleId: "555-55-55-5555"
          operation: "points"
          expression: "gte"
          value: 875
        ) {
          condition {
            id
          }
          errors
        }
      }
```

The actions:

Get 1 point when you click on a like button:

```
      mutation {
        createAction (
          name: "Click like button"
          value: 1
        ) {
          action {
            id
          }
          errors
        }
      }
```

Get 10 points when you write an article:

```
      mutation {
        createAction (
          name: "Post an article"
          value: 10
        ) {
          action {
            id
          }
          errors
        }
      }
```

Get 5 points when you read a document

```
      mutation {
        createAction (
          name: "Read important document"
          value: 5
        ) {
          action {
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
          actionId: "activityId"
        ) {
          activity {
            id
          }
          errors
        }
      }
```