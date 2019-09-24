# **`dog`**
| column_name   | datatype | detail                                          |
|---------------|----------|-------------------------------------------------|
| `id`          | Number   | required: true, primary key                     |
| `owner`       | ObjectId | required: true, ref: "users"                    |
| `name`        | String   | required: true                                  |
| `age`         | Number   | required: true, positive number                 |
| `breed`       | String   | required: true                                  |
| `gender`      | String   | required: true, in ["male", "female", "other]   |
| `date`        | Date     | default: Date.now                               |

# **`request`**
| column_name   | datatype | detail                               |
|---------------|----------|--------------------------------------|
| `id`          | Number   | required: true, primary key          |
| `walk`        | ObjectId | required: true, ref: "walks"         |
| `requester`   | ObjectId | required: true, ref: "users          |
| `status`      | String   | required: true, default: "pending"   |
| `date`        | Date     | default: Date.now                    |