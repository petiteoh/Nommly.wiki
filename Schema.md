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

## `user_preferences`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `preferable_id`     | integer           | not null                 |
| `preferable_type`   | integer           | not null                 |
| `preferred`         | boolean           | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `recipes`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `title`             | string            | not null                 |
| `description`       | text              |                          |
| `calories`          | integer           |                          |
| `time`              | date              |                          |
| `cuisine_id`        | integer           | not null                 |
| `course_id`         | integer           | not null                 |
| `directions`        | text              | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `ingredients`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `ingredient`        | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `recipe_ingredients`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `recipe_id`         | integer           | not null                 |
| `ingredient_id`     | integer           | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `cuisines`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `cuisine`           | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `courses`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `course`            | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `yums`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `user_id`           | integer           | not null, indexed        |
| `recipe_id`         | integer           | not null, indexed        |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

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
