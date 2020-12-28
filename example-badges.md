# Adding badges

In this example we want to reward the user when they do a specific action: Reading an onboarding document.

The reward:

```
      mutation {
        createReward (
          input: {
            name: "Onboarding ninja"
            category: "badge"
            description: "Now you know everything about our company."
            imageUrl: "https://www.your-image.com/with-a-badge.svg"
          }
        ) {
          reward {
            id
          }
          errors
        }
      }
```

The action

```
      mutation {
        createAction (
          name: "onboarding-document"
          value: 0
        ) {
          action {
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
          actionId: "333-33-33-3333"
          operation: "counter"
          expression: "eq"
          value: 1
        ) {
          condition {
            id
          }
          errors
        }
      }
```

A user can earn this reward when this activity is performed:

```
      mutation {
        createActivity (
          receiverId: "userId"
          actionId: "activityId"
        ) {
          activity {
            id
          }
          errors
        }
      }
```