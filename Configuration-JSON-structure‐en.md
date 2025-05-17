# JSON Configuration Structure

Creating dynamic forms requires certain specific fields to be displayed correctly.

We will separate the sections into Individual Field Validations and Global Field Validations.

## General Requirements

Any file you wish to upload or write within the JSON Editor must be valid JSON; this means that it must adhere to the structure of a JSON file.

## Requirements for Individual Fields:

Within JSON file configurations, there are two fields that must exist: the `formTitle` and `fields` fields. The `fields` field contains all the necessary information for the configuration of each and every field in the form, as well as the individual validations for each of them. The `formTitle` field stores the title of the form.

The following are the Input field structures supported by this application:

### Number Field:
Allows you to enter an integer.

```
{
"name": String,
"label": String,
"type": "number",
"default": Boolean,
"validations": [Array]
}
```

Available validations: `maxLength`, `minLength`, and `required`

### Text Field:
Allows you to enter text.

```
{
"name": String,
"label": String,
"type": "text",
"default": Boolean,
"validations": [Array]
}
```

Available validations: `maxLength`, `minLength`, `regex`, and `required`

### "Email" Field:
Allows you to enter text in email format.

```
{
"name": String,
"label": String,
"type": "email",
"default": Boolean,
"validations": [Array]
}
```

Available validations: `maxLength`, `minLength`, `regex`, and `required`

### Selectable Field Type:

```
{
"name": String,
"label": String,
"type": "email",
"default": Boolean,
"options": [Array],
"validations": [Array]
}
```

Available validations: `required`

### Field Validation:

`required` Validation Type:
```
{
"type": "required",
"message": "Message to display if the entered data does not meet the validation."
}
```
`maxLength` validation:
```
{
"type": "maxLength",
"value": number,
"message": "Message to display if the entered data does not meet the validation."
}
```
`minLength` validation:
```
{
"type": "minLength",
"value": number,
"message": "Message to display if the entered data does not meet the validation."
}
```
`regex` validation:
```
{
"type": "regex",
"pattern": String,
"message": "Message to display if the entered data does not meet the validation."
}
```

## General Validation Requirements.
General validations are only processed if the 'formRules' field exists in the JSON file, so it is not an initial validation requirement, but it is necessary if you want to perform more global or general validations for the entire form.

The following are the general validation field structures that can be used by this application:

#### Range Validation:
Evaluates whether a data item falls within a range of minimum (`min`) and maximum (`max`) values. If it falls within these values, it is validated; if not, a custom error message is displayed.

```
{
"type": "range",
"field": "age",
"min": number, //Minimum allowed value
"max": number, //Maximum allowed value
"message": "Message to display if the entered data does not meet validation."
}
```

#### Match Field Type Validation:
Evaluates whether the data in a "source" field and a "target" field are equal. If they are equal, the validation is confirmed; otherwise, a custom error message is displayed.
```
{
"type": "matchField",
"field": String, //Name of the source field for the comparison
"target": String, //Name of the target field for the comparison
"message": "Message to display if the entered data does not meet validation."
}
```

#### Corporate Domain Validation (Domain):
Evaluates whether the domain of an entered email matches those already preset in the "allowedDomains" array. The "field" field should be the field you want to validate.

```
{
"type": "domain",
"field": String,
"allowedDomains": [Array],
"message": "Message to display if the entered domain fails validation."
}
```