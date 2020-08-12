# MongoDB Schema

## `users`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | string            | not null, primary key    |
| `email`             | string            | not null, indexed, unique|
| `handle`            | string            | not null                 |
| `hero_points`       | integer           | not null, default: 0     |
| `password`          | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `posts`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | string            | not null, primary key    |
| `creator_id`        | string            |                          |
| `image`             | string            |                          |
| `title`             | string            | not null                 |
| `description`       | text              | not null                 |
| `category_id`       | string            | not null                 |
| `material_ids`      | string            | not null                 |
| `location_id`       | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `categories`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | string            | not null, primary key    |
| `name`              | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `materials`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | string            | not null, primary key    |
| `name`              | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

## `locations`
| column name         | data type         | details                  |
|-	              |-	          |-	                     |
| `id`                | string            | not null, primary key    |
| `name`              | string            | not null                 |
| `created_at`        | datetime          | not null                 |
| `updated_at`        | datetime          | not null                 |

BONUS
## `Calculator`
## `Comments`
## `Following`