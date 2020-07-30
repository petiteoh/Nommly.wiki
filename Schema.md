# Postgres Database Schema

## `users`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `email`             | string            | not null, indexed, unique|
| `display_name`      | string            | not null                 |
| `icon_url`          | string            |                          |
| `password_digest`   | string            | not null                 |
| `session_token`     | string            | not null, indexed, unique|
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> index on `email, unique: true` <br>
> index on `session_token, unique: true` <br>
<br>

## `user_preferences`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `preferable_id`     | integer           | not null                 |
| `preferable_type`   | integer           | not null                 |
| `preferred`         | boolean           | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> `preferable_id` and `preferable_type` references `users`, `cuisines`, and `ingredients`<br>
> index on `[:preferable_id, preferable_type], unique: true`
<br>

## `recipes`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `creator`           | string            |                          |
| `title`             | string            | not null                 |
| `description`       | text              | not null                 |
| `calories`          | integer           |                          |
| `total_time`        | time              |                          |
| `cuisine_id`        | integer           | not null                 |
| `course_id`         | integer           | not null                 |
| `directions`        | text              | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> `cuisine_id` references `cuisines` <br>
> `course_id` references `courses` <br>
> index on `cuisine_id` <br>
> index on `course_id` 
<br>

## `ingredients`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `ingredient`        | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> index on `ingredient, unique: true` 
<br>

## `recipe_ingredients`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `recipe_id`         | integer           | not null                 |
| `ingredient_id`     | integer           | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> `recipe_id` references `recipes` <br>
> `ingredient_id` references `ingredients` <br>
> index on `[:recipe_id, :ingredient_id], unique: true`
<br>

## `cuisines`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `cuisine`           | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> index on `cuisine, unique: true` 
<br>

## `courses`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `course`            | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> index on `course, unique: true` 
<br>

## `yums`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `user_id`           | integer           | not null, indexed        |
| `recipe_id`         | integer           | not null, indexed        |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> `user_id` references `users` <br>
> `recipe_id` references `recipes` <br>
> index on [:user_id, :recipe_id], unique: true`
<br>

***
BONUS

## `recipe_tags`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| recipe_id           | integer           | not null, indexed        |
| tag_id              | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

## `hashtags`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| tag                 | string            | not null                 |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

## `reviews`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| rating              | integer           | not null                 |
| review              | text              | not null                 |
| user_id             | integer           | not null, indexed        |
| recipe_id           | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

## `likes`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| user_id             | integer           | not null, indexed        |
| review_id           | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

## `flags`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| user_id             | integer           | not null, indexed        |
| review_id           | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

## `bloggers`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| email               | string            | not null, indexed, unique|
| display_name        | string            | not null                 |
| bio                 | string            | not null                 |
| website             | string            | not null                 |
| icon_url            | string            | not null                 |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |
