# Data dictionary

| Conceptual name| Data type        | Business rules            |
| ---------------|:----------------:| :-------------------------|
| Name           | text             | required, alphanum, length [1, 150]. Help text : "Text with a maximum of 150 chars." |
| Description    | text             | required, alphanum, length [1, 1000] Help text : "Text with a maximum of 1000 chars." |
| Start date     | DATE             | required, pattern = YYYY/MM/DD |
| End date       | DATE             | optional, pattern = YYYY/MM/DD. Help text : "If set, must be after start date." |
| Production     | BOOLEAN          | required, yes/no action (no by default) |