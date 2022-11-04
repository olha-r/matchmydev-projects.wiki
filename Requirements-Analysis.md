# Data dictionary

| Conceptual name| Data type | Business rules            |
| ---------------|:---------:| :-------------------------|
| Name           | text      | required, unique, alphanum, length [1, 150]. Help text : "Text with a maximum of 150 chars. Must be unique." |
| Code           | text      | required, unique, alphanum, length [1, 20]. Help text : "Text with a maximum of 20 chars. Must be unique." |
| Description    | text      | required, alphanum, length [1, 1000] Help text : "Text with a maximum of 1000 chars." |
| Start date     | DATE      | required, pattern = YYYY/MM/DD |
| End date       | DATE      | optional, less than or equal today (date of input) and after start date, pattern = YYYY/MM/DD. Help text : "If set, must be after start date and less than or equal today." |
| Production     | BOOLEAN   | required, yes/no action (no by default) |