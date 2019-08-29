## `users`
### Build custom user model to extend over Django's existing user model (adding some foreign keys and maybe profile image)


|**column**        |**data type**|**details**                   |
|:-----------------|:------------|:-----------------------------|
|`profile_pic`     |imageField   |not null                      |
|`teachers`        |manytomany   |not null, foreign key         |
|`parents`         |manytomany   |not null, foreign key         |
|`birthdate`       |date         |null                          |
|`age`             |integerfield |not null                      |
|`role`            |charfield    |not null                      |


## `reviews`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integerfield |not null, primary key          |
|`title`           |charfield    |not null                       |
|`body`            |textfield    |not null                       |
|`teacher`         |onetoone     |not null, indexed, foreign key |
|`student`         |onetoone     |not null, indexed, foreign key |
|`score`           |integerfield |not null                       |
|`created_at`      |datetime     |not null                       |

## `comments`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integerfield |not null, primary key          |
|`body`            |textfield    |not null                       |
|`author`          |onetoone     |not null, indexed, foreign key |
|`review`          |onetoone     |not null, indexed, foreign key |
|`created_at`      |datetime     |not null                       |