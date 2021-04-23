# Intro
In order to make use of this library for parsing or constructing JSON, at least an entry-level understanding of JSON format is required. This page will be a brief explanation of what elements make up a JSON file for those who wish to understand it. This will not be a full in-depth explanation of the entirety of the rules of JSON, for that you should seek out an official specification/documentation of JSON format.

# Elements

There are essentially 3 different elements that make up JSON. These elements are combined together to create the structure of your file.
- Objects
- Arrays
- Values

A **JSON object** is enclosed by curly braces `{}` and contains an unordered collection of key:value pairs separated by commas. The order in which these key:value pairs appear has no significance to the actual data. Elements are accessed by the key value preceding them. The outermost element of a JSON file will always be a JSON object.

This is an example of a JSON object:
```
{
    "name": "Cattimus",
    "ID": 12345,
    "ratio": 17.41,
    "enabled": false,
    "likes": null
}
```

A **JSON array** is enclosed by square brackets `[]` and contains an ordered collection of values. The order of these items matter because values are accessed by the number they appear instead of a key value.

This is an example of a JSON array:
```
[
    1,
    15.6,
    true,
    "Cattimus"
]
```

A **Value** in JSON can be a set number of different things:
- String: text data enclosed by `""`
- Number: A whole number or a decimal not enclosed by any formatting characters
- Condition: true/false not enclosed by any formatting characters
- Null: the text value null not enclosed by any formatting characters
- JSON object: formatted in text and enclosed by `{}` like any other JSON object
- JSON array: formatted in text and enclosed by `[]` like any other JSON array