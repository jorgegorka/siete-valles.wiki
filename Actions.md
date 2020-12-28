# Actions

Here you define what a user can do in order to gain rewards. For instance: "click a button", "read an article", "download a file"...

## Fields

**name**: (S) The name of the action. Like "Send a comment"

**description**: (T) A detailed description of the action

**value**: (I) The number of points that this action is worth.  When a receiver performs this action will gain those points. It can be zero.

```
      query {
        actions {
          name
          value
          activities {
            id
          }
        }
      }
```