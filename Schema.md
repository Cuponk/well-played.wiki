# Schema

# MongoDB Database Schema
## `users`

| column name | data type | details
| - | - | - |
| `id` | string | not null, primary key |
| `email` | string | not null, indexed, unique |
| `username` | string | not null |
| `hashedPassword` | string | not null |
| `friends` | array | not null, default=[] |
| `owned_games` | array | not null, default=[] |
| `wishlist_games` | array | not null, default=[] |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `username, unique: true`

## `games`
| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `title` | string | not null, indexed |
| `release_year` | number | not null |
| `genre` | string | not null |
| `genre_tags` | object/array | not null |
| `portrait` | string | not null |
| `max_players` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`
* index on `genre`

## `friendships`
| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `sender` | string | not null, foreign_key, indexed |
| `receiver` | string | not null, foreign_key, indexed |
| `accepted` | boolean | not null |

* index on `sender` and `receiver`

## `reviews`
| column name | data type | details
| - | - | - |
| `id` | bigint | not null, primary key |
| `author` | string | not null, foreign_key, indexed |
| `game` | references | not null, foreign_key, indexed |
| `body` | text | not null |
| `ratings` | number | not null |
| `gameplay` | number | not null |
| `story` | number | not null |
| `visuals` | number | not null |

