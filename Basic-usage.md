# Basic info
In order to utilize the library, you will need to `#include` the header file `x_to_json.h`, which is provided in the "include" directory after compilation. If you wish to statically link your program, you will be linking against `x_to_json_static`. If you wish to dynamically link your program, you will be linking against `x_to_json_dynamic`. If you are on windows, a .dll file will be generated along with the associated library files. If you are on linux, a `.so` and a `.a` file will be generated.

x_to_json introduces 3 classes to help interact with JSON data:

- json_object
- json_array
- value

These objects are explored fully in the section "Advanced usage"

# Building JSON
As in JSON, the root object is a `json_object`. Values can be accessed by using the syntax `root["key"]`. 

Since the `=` operator has been overloaded for the value class, you may use this simple syntax to assign values to members: `root["key"] = [any valid json value]`. If this value does not exist, it will be created after a line like that. If the value already exists, it will be overwritten. You may also chain this syntax to access sub-members like so: `root["user"]["ID"] = [any valid json value]`.

Nested JSON objects and arrays may only have the type `json_object*` or `json_array*`. This is because copy-by-value requires copying ALL sub-objects by value and can lead to massive performance overhead. The proper syntax for creating a nested object is as follows:
```
root["user"] = new json_object();
root["user"]["id"] = 1234567;
root["user"]["enabled"] = true;

json_array* arr = new json_array();
arr.add(1234567);

root["likes"] = arr;
```

A `json_object` may be converted to a string (to be saved to a file for instance) using the `to_string()` member function. If you wish for your JSON to be properly formatted to be human readable, use the `beautify_json()` function defined in `x_to_json.h`. This will format your JSON string to be indented with 4 spaces when appropriate. By default the result of `to_string()` will be a properly formatted JSON string with no indentation.

# Parsing JSON
To parse JSON, pass any valid json string to the constructor of `json_object`. This will attempt to parse the string and create an object that contains the data. Ex: `json_object root([json_string])`.

To access members of the json object, use the `[]` operator. This may be chained to access sub-elements like so: `root["user"]["ID"]`. You will need to manually check the type and cast to the resulting value if you wish to be secure. The two most worrying objects to cast to are `json_object*` and `json_array` because they contain logic, not just data. You may build on top of this parsed JSON using the methods in the section above if you desire.