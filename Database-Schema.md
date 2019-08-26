## `users`
### Build custom user model to extend over Django's existing user model
* more to cover cases where we want to add more to the user model like profile images
|**column**        |**data type**|**details**                   |
|:-----------------|:------------|:-----------------------------|
|`img_url`         |string       |not null                      |
|`teacher_id`      |integer      |not null, foreign key         |
|`parent_id`       |integer      |not null, foreign key         |

## `reviews`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integer      |not null, primary key          |
|`title`           |charfield    |not null                       |
|`body`            |textfield    |not null                       |
|`teacher_id`      |integer      |not null, indexed, foreign key |
|`student_id`      |integer      |not null, indexed, foreign key |
|`score`           |integer      |not null                       |
|`created_at`      |datetime     |not null                       |

## `comments`
|**column**        |**data type**|**details**                    |
|------------------|-------------|-------------------------------|
|`id`              |integer      |not null, primary key          |
|`body`            |textfield    |not null                       |
|`author_id`       |integer      |not null, indexed, foreign key |
|`review_id`       |integer      |not null, indexed, foreign key |
|`created_at`      |datetime     |not null                       |