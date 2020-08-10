# MongoDB Schema

## `users`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `email`             | string            | not null, indexed, unique|
| `handle`            | string            | not null                 |
| `hero_points`       | integer           | not null, default: 0     |
| `password`          | string            | not null                 |
| `session_token`     | string            | not null, indexed, unique|
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

> index on `email, unique: true` <br>
> index on `session_token, unique: true` <br>
<br>

## `posts`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `creator`           | string            |                          |
| `image`             | string            |                          |
| `title`             | string            | not null                 |
| `description`       | text              | not null                 |
| `category_id`       | integer           |                          |
| `material_id`       | integer           |                          |
| `location_id`       | integer           | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `categories`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `name`              | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `materials`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `name`              | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `locations`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | integer           | not null, primary key    |
| `name`              | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

BONUS
## `Calculator`
## `Comments`
## `Following`