# Basic info
In order to utilize the library, you will need to `#include` the header file `x_to_json.h`, which is provided in the "include" directory after compilation. If you wish to statically link your program, you will be linking against `x_to_json_static`. If you wish to dynamically link your program, you will be linking against `x_to_json_dynamic`. See [Build instructions](https://github.com/Cattimus/x_to_json/wiki/Build-instructions) for information on how to build the library from source.

To see more detailed documentation and exploration of these topics, visit [Advanced usage](https://github.com/Cattimus/x_to_json/wiki/Advanced-usage).

# Assigning members
As in JSON, the root object is a `json_object`. This means the first step is to create a `json_object`.

Members will be of type `value`. `value` objects can only be a specific range of types and values. For more information on this, read the 'value' section under [Advanced usage](https://github.com/Cattimus/x_to_json/wiki/Advanced-usage#value). This is important if you are unfamiliar with JSON or have not used any other JSON library implementations before.

Members can be created and accessed through the same syntax. If you were to create a `json_object` called `root`. You could assign new members to it with the following syntax: `root["key"] = value`

Nested JSON objects and arrays may only have the type `json_object*` or `json_array*`. This is because copy-by-value requires copying ALL sub-objects by value and can lead to massive performance overhead. The following are examples of how to assign members:

```c++
root["user"] = new json_object();
root["user"]["id"] = 1234567;
root["user"]["enabled"] = true;

json_array* arr = new json_array();
arr->add(1234567);

root["likes"] = arr;
```

# Accessing members

Members are accessed in a similar way to the section above. One key difference is that when you are accessing rather than assigning, an explicit typecast is required. Here is a series of examples for how to access data:
```c++
int64_t user_id = (int64_t)root["user"]["id"];

string username = root["user"]["name"].to_string();

cout << "User specifier is: " << root["user"]["specifier"];

json_array* arr = NULL;
if(root["user"]["likes"].is_array())
{
    arr = root["user"]["likes"];
}

json_object* obj = NULL;
if(root["user"]["friends"].is_object())
{
    obj = root["user"]["friends"];
}
```

### Note:
It is **EXTREMELY IMPORTANT** to always check the type of the `value` object before casting to `json_object*` or `json_array*` as shown above.  Since the `json_object` and `json_array` classes contain logic as well as data, failure to check for the correct type may result in arbitrary code execution if the error is not caught in an exception. x_to_json makes a large effort to prevent this kind of error, but it is not guaranteed to be impossible. 

# Printing to console
Every object provided by x_to_json contains a built-in `to_string()` member function as well as an overloaded `<<` operator. If you wish to print a member for debug, the syntax is simply `printf("%s\n", root["key"].to_string())` or `cout << root["key"]`. The latter method is recommended for simplicity.

# Writing to file and formatting
In order to produce a valid JSON string, you should use the `to_string()` function from a `json_object`. Provided the object is properly constructed, the resulting output string should be valid JSON. This string can be written directly to a file. If you wish to format the resulting JSON file, use the `beautify_json()` function provided in `x_to_json.h`.
