## birth

Example: https://tour.json-schema.org/content/02-Primitive-Types/03-Constraining-Number

{
  "dateOfBirth": {
    "type": "object",
    "properties": {
      "year": {
        "type": "integer",
        "minimum": 1964,
        "maximum": 2024
      },
      ...
    }
  }
}

- dateOfBirth.month should be between 1 and 12. Optional.
- dateOfBirth.day should be between 1 and 31.Optional.
