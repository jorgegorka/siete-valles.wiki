# Achievements

Achievements are rewards earned by a specific receiver.

They are created internally based on activities and rules.

```
      query {
        achievements {
          receiver {
            externalId
            points
          }
          reward {
            name
          }
        }
      }
```