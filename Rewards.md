Rewards are prizes receivers can win.  Rules determine if an activity has achieved the receiver a reward.

If there are many rules linked to the same reward, the **first one to become valid** will award the reward to the user.  A specific user can only receive the same reward once. 

To clarify concepts between rules and conditions:

- A user will receive a reward whenever **any** of the rules linked to that reward is completed.
- **All** conditions of a rule must be met in order for the rule to be completed.

## Fields

name: (S) The name of the reward. For instance "Night owl" or "Level 35".

category: (S) it can be either _badge_ or _level_ 

description: (T) A text explaining the reward.

active:  (B) Is the reward active?

image_url: (S) The url of an image that represents the reward.

```
      query {
        rewards {
          name
          imageUrl
          rules {
            id
          }
          achievements{
            id
          }
        }
      }
```