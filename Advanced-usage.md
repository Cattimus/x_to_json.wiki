This section will give more detailed documentation on the types provided by the library and how they work. For absolutely full detailed understanding, it would be best to go through the code on your own and examine how it works, as the program is not very large.

# Value
The most important of these types is the `value` type. Values have been implemented to be a container class that will hold specific kinds of data, as well as information about the data it's holding. An enum has been defined in the header `json_types.h` to keep track of this data. A value object will map to the following types:

0. `None: null`
1. `Number: int64_t`
2. `Decimal: double`
3. `Text: const char*`
4. `Condition: bool`
5. `Object: json_object*`
6. `Array: json_array*`

### Assignment:
Values may be assigned in a varitety of ways. The easiest (and therefore preferred) format is by using the overloaded `=` operator. the `=` operator has been overloaded for all valid types and other `value` objects. This syntax is the type demonstrated in the previous sections.


`root["key"] = [valid json value]`

Another method of assigning to a value object is by using the provided constructors. Internally this is the same as using the assignment operator.

`root["key"] = new value([valid json value])`

### Null types:

If you wish to have a null type, simply use a new `value` with an empty constructor like so:

`root["empty"] = new value()`

### Type checking:
Since the data held in a `value` object is unknown to the compiler, it is necessary to store the type internally. This is accomplished using the enum described above. There are two primary ways to check type:

Accessing the type member variable:

`if(root["key"].type == json_type::number)`

Using the built in type checking member functions:

`if(root["key"].is_[type]())`

### Typecasting:
Similar to assignment, the library provides multiple methods of typecasting and type checking. If you attempt to cast the value object to something that does not match it's internal value, it will throw an invalid argument exception. However, do not count on this functionality to avoid undefined behavior. It is always preferred to check the internal type before casting, particularly with `json_object*` and `json_array*` casts. Since these objects contain both data and logic, it may result in arbitrary code execution. It is **VERY** important to **ALWAYS** check the type before you cast to either of these types.

explicit cast:
`[type] var = ([type])root["key"]`

member function cast:
`[type] var = root["key"].to_[type]()`

Implicit cast will only work on `json_object*` and `json_array*` for syntax convenience. It is highly recommended you do **NOT** do this without checking the type first.
`json_obj* test = root["key"]`

### Memory management:
If this object is a child object (held within a `json_object` or a `json_array`), then it will be deleted automatically when the parent object is deleted. Dynamic memory is automatically managed by the type when assignment happens and when the object's destructor is called.

# Json Array
Json arrays are a fairly simple type. Essentially they are a dynamic array that holds `value` objects. This is internally implemented as `std::vector`.

### Adding members:
Members may be added through the use of the `json_array.add()` function. This function has been overloaded to include all of the valid types.

### Iteration:
Iterating through the list of members may be achieved in one of two methods. You may either iterate using the `count()` member function and the `[]` operator, or you may use modern c++'s `auto` syntax. Examples for both will be provided below.

`auto` syntax: (preferred)
```c++
for(auto it : arr.items())
{
    //do things with it here
}
```

c-style for loop syntax:
```c++
for(int i = 0; i < arr.count(); i++)
{
    //do things with arr[i] here
}
```

### Note:
if you wish to mutate the data held in the `json_array`, you must use the c-style for loop syntax. `items()` is intended primarily to make it easier to iterate through the values during JSON parsing. As a result, the vector it returns is `const` and cannot be mutated.

# Json_object
`json_object` internally utilizes an `std::map` to contain the key:value pairs. Operators have been overloaded to make accessing data members easier.

### Accessing data members
Data members can be accessed primarily through the `[]` operator. Given a key value, the `[]` operator will return a reference to the `value` object pointed to by that key. Due to the internal type tracking of the `value` object, it is possible to chain this operator for an easier and more intuitive syntax. This operator is set-get since it simply returns a reference.

Assigning members:

`root["key"] = [valid json value]`

Assigning members to child objects:

`root["key"]["key"] = [valid json value]`

Accessing child array:

`root["key"][0]`

json_object -> json_object -> json_array -> json_object:

`root["key"]["key2"][0]["member"] = [valid json value]`

### Iteration
You may on occasion find yourself interacting with poorly-crafted (in my opinon) JSON data which utilizes a JSON object to store objects like a JSON array. This is somewhat common although I'm not entirely sure why. To deal with that problem `json_object` also has an `items()` member function that works fairly similarly to `json_array`. The only difference is that `json_object` internally uses `std::map`.

Functionally this means that you will access the data members like so:

```c++
for(auto it: obj.items())
{
    string key = it.0;
    value* val = it.1;
}
```

Since the value object is actually type value*, you may use this syntax to mutate it even though it is a `const` iterator.