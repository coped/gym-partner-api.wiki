**This wiki page is under construction. The information provided here is not yet complete.**

The following tables represent the current data structure for Gym Partner.


| **users**       |            |
| ---             | ---        |
| primary key     | *integer*  |
| name            | *string*   |
| email           | *string*   | 
| password_digest | *string*   |
| timestamps      | *datetime* |

*has many:*

| **workouts**    |            |
| ---             | ---        |
| name            | *string*   |
| email           | *string*   | 
| password_digest | *string*   |
| timestamps      | *datetime* |

**To be continued:**
