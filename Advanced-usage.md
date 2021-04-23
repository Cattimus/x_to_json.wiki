This section will give more detailed documentation on the types provided by the library and how they work. For absolutely full detailed understanding, it would be best to go through the code on your own and examine how it works, as the program is not very large.

# Value
The most important of these types is the `value` type. Values have been implemented to be a container class that will hold specific kinds of data, as well as information about the data it's holding. An enum has been defined in the header `json_types.h` to keep track of this data. A value object will map to the following types:

0. `None: NULL`
1. `Number: int64_t`
2. `Decimal: double`
3. `Text: const char*`
4. `Condition: bool`
5. `Object: json_object*`
6. `Array: json_array*`

The value type implements casting (explicit for primitive types, implicit for `json_object*` and `json_array*` to simplify syntax), member functions for casting like `to_int()`, and type check functions such as `is_int()`. You may also check the type manually, as the `type` member is public. This library will attempt to check the type during a cast, and if the type it is being cast to does not match the internal type, it will generally throw an error. However, it is best to check the type manually rather than relying on this functionality.

It is **VERY** important to keep track of types when working with `value` objects, since an incorrect cast could lead to critical vulnerabilities like remote code execution. You should **ALWAYS** check the type before casting to `json_object*` or `json_array*`. Failure to do so may lead to undefined behavior.

Values can be assigned simply by using the `=` operator, as it has been overloaded for all the supported types. Additionally constructors can be used like so: `value([valid json value])`. All memory held by a `value` object is dynamically allocated, and will be freed by the destructor automatically when it is deleted.

# Json Array
Json arrays are a fairly simple type. Values can be added to an array by using `array.add([any valid json value])`. Members can be accessed by using `array[index]`. The number of elements can be accessed by using the `count()` member function. You may also directly access a (const) version of the internal vector by using the `items()` member function. This is intended to be used for lazy iteration in the form of `for(auto it : arr.items())`.