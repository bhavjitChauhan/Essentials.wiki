The Essentials library offers a set of functions to convert text cases.

## Table
Case | Description
:--- | :---
Title | The first letter of every word is capitalized.
Camel | The first letter of every word is capitalized excluding the first word. No spaces.
Kebab | The separation of words is indicated by a hyphen (`-`).
Snake | The separation of words is indicated by an underscore (`_`).

## Examples
### Title Case
Input | Output
:--- | :---
`normal text` | `Normal Text`
`camelCase` | `Camel Case`
`kebab-case` | `Kebab Case`
`snake_case` | `Snake Case`

### Camel Case
Input | Output
:--- | :---
`normal text` | `normalText`
`kebab-case` | `kebabCase`
`snake_case` | `snakeCase`

### Kebab Case
Input | Output
:--- | :---
`normal text` | `normal-text`
`camelCase` | `camel-case`
`snake_case` | `snake-case`

### Snake Case
Input | Output
:--- | :---
`normal text` | `normal_text`
`camelCase` | `camel_case`
`kebab-case` | `kebab_case`