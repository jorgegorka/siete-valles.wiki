# Receivers

Link your users with this application. Probably the first thing you want to do is to create as many receivers as users you want to gamify.

### Fields

**external_id**: Your user ID

**points**: The total number of points this user has already achieved. For cache purposes.

```
query {
        receivers {
          externalId
          points
          achievements {
            id
          }
          activities {
            id
          }
        }
      }
```