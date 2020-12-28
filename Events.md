# Events

Here you define what a user can do in order to gain rewards. For instance: "click a button", "read an article", "download a file"...

## Fields

**name**: (S) The name of the event. Like "Send a comment"

**description**: (T) A detailed description of the event

**value**: (I) The number of points that this event is worth.  When a receiver performs this event will gain those points. It can be zero.

```
      query {
        events {
          name
          value
          activities {
            id
          }
        }
      }
```