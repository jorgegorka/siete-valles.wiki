# Measuring activities in a timeframe

In this example we want to reward users that have performed activities during a specific timeframe.

When the rule is created we can add a start and/or end date.  Only activities that are performed in that period of time will be counted toward achieving the reward.

If only start date is provided only activities with a date equal or greater than the start date will count.

If only end date is provided only activities with a date equal or lower than the end date will count.

If both dates are provided only activities between those dates will be counted.

The reward:

```
      mutation {
        createReward (
          input: {
            name: "Hacktober Fest Star"
            category: "badge"
            description: "You have contributed to at least 4 projects during Hacktober Fest."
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
          name: "hacktoberfest-contributor"
          value: 1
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
          startsAt: "2020-01-01T00:00:00Z"
          endsAt: "2020-01-07T23:59:59Z"
          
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
          expression: "gte"
          value: 4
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