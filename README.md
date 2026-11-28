# Roots & Routes — Lab 5

## Part 1: API exploration

1. Response structure: The `/alpha/GH` endpoint returns a single JSON object, not an array.
2. Country name expression: `data.name`
3. Capital expression: `data.capital`
4. Additional property: `data.area` is the country's area in square kilometers.

## Part 4: Testing

| Country | Result / issues |
| --- | --- |
| Ghana | Returned Ghana, Accra, Africa, Western Africa, 31,072,945, and 🇬🇭. |
| Jamaica | Returned Jamaica, Kingston, Americas, Caribbean, 2,961,161, and 🇯🇲. |
| Kenya | Returned Kenya, Nairobi, Africa, Eastern Africa, 53,771,300, and 🇰🇪. |

Additional detail implemented: Flag emoji from `data.flag`.
