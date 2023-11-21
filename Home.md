# Welcome to the requirement-api wiki!



## Syntax
```YML
pathName:
  requirements:
    minimumRequirements: 1
    requirement_name:
      type: "requirement type"
      successActions:
      - "[ACTIONTYPE] ACTION"
      - "[ACTIONTYPE] ACTION"
      denyActions:
      - "[ACTIONTYPE] ACTION"
      - "[ACTIONTYPE] ACTION"
  denyActions:
    - "[ACTIONTYPE] ACTION"
    - "[ACTIONTYPE] ACTION"
```



## Requirement types

When inverting requirements, make sure you put the type in quotation marks. This is because "!" is a special symbol in YAML so it will break the syntax.
ex: type: "!has permission"



### Has permission
```YML
type: "has permission"
permission: "your.permission.node"
```
Checks if the player has the specified permission.

To invert the requirement (Check if the player doesn't have the permission) you can simply add the exclamation mark before the type name (like this type: "!has permission").


### Has money
```YML
type: "has money"
amount: "your amount"
```
Checks if the player has the specified amount of money ([Vault](https://www.spigotmc.org/resources/34315/) is required).

To invert the requirement (Check if the player doesn't have the amount of money) you can simply add the exclamation mark before the type name (like this type: "!has money").


### Has exp
```YML
type: "has exp"
amount: "amount level"
level: boolean # true or false
```
Checks if the player has the exp level or points.

If the level option does not exist, it will check for exp points by default

To invert the requirement (Check if the input doesn't match the output) you can simply add the exclamation mark before the type name (like this type: "!has exp").


### String Equals
```YML
type: "string equals"
input: "TEXT"
output: "TEXT"
```
Checks if input: matches output: (Case sensitive).

To invert the requirement (Check if the input doesn't match the output) you can simply add the exclamation mark before the type name (like this type: "!string equals").


### String Equals Ignore Case
```YML
type: "string equals ignorecase"
input: "TEXT"
output: "TEXT"
```
Checks if input: matches output: (Case insensitive).

To invert the requirement (Check if the input doesn't match the output) you can simply add the exclamation mark before the type name (like this type: "!string equals ignorecase").


### String Contains
```YML
type: "string contains"
input: "TEXT"
output: "TEXT"
```
Checks if input: contains output: (Case sensitive).

To invert the requirement (Check if the input doesn't contain the output) you can simply add the exclamation mark before the type name (like this type: "!string contains").


### Comparators
```YML
type: (==, >=, <=, !=, >, <)
input: #
output: #
```
Compares `input` with `output`.

#### Available options
`==`: `input` equals to `output`.

`>=`: `input` greater than or equals to `output`.

`<=`: `input` less than or equals to `output`.

`!=`: `input` not equals to `output`.

`>`: `input` greater than `output`.

`<`: `input` less than `output`.