# Postgres Database Schema

## `Users`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| email               | string            | not null, indexed, unique|
| display_name        | string            | not null                 |
| display_picture_url | string            |                          |
| password_digest     | string            | not null                 |
| session_token       | string            | not null, indexed, unique|
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

**users can only 'yum' recipes but not post them
**they search on yummly to find a recipe and will be brought to a page with basic information on the recipe
**then they have the option to click an external link that brings the user to an external blog

## `Bloggers`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| email               | string            | not null, indexed, unique|
| display_name        | string            | not null                 |
| bio                 | string            | not null                 |
| website             | string            | not null                 |
| display_picture_url | string            | not null                 |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

**if Yummly pulls recipes from google based on bloggers that implement their API, how would I implement that into my clone?
**do I need to make a table for these bloggers?
**only bloggers with an official food blog on google can host a profile that can manage their recipes

## `Yums`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| user_id             | integer           | not null, indexed        |
| recipe_id           | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

**this is a joins table to group all the recipes that a user yummed

## `Recipes`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| title               | string            | not null                 |
| description         | string            |                          |
| ingredients         | string            | not null                 |
| nutrition           | string            |                          |
| time                | date              |                          |
| directions          | date              | not null                 |
| display_picture_url | string            |                          |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

**if this information is fetched with yummly API how will I implement?
**if the recipe accumulates all the ratings from the comment section, should ratings get a solo table?
**if the nutrition section has broken down macros, do i need individual columns for those (eg: fiber, carbs, sodium)

## `Recipe_tags`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| recipe_id           | integer           | not null, indexed        |
| tag_id              | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

## `Hashtags`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| tag                 | string            | not null                 |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

**how would I create a few hashtags at once? does it get parsed by spaces? a bit confused may be overthinking

## `Comments`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| rating              | integer           | not null                 |
| body                | string            | not null                 |
| user_id             | integer           | not null, indexed        |
| recipe_id           | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

**comments has likes and can be flagged... where does this go? I created joins tables for both preemptively

## `Likes`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| user_id             | integer           | not null, indexed        |
| comment_id          | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

## `Flags`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| id                  | integer           | not null, primary key    |
| user_id             | integer           | not null, indexed        |
| comment_id          | integer           | not null, indexed        |
| created_at          | datetime          | not null                 |
| updated_at          | datetime          | not null                 |

