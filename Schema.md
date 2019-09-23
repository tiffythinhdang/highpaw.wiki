# **`request`**
| column_name   | datatype | detail                               |
|---------------|----------|--------------------------------------|
| `id`          | Number   | required: true, primary key          |
| `walk`        | ObjectId | required: true, ref: "walks"         |
| `requester`   | ObjectId | required: true, ref: "users          |
| `status`      | String   | required: true, default: "pending"   |
| `date`        | Date     | default: Date.now                    |