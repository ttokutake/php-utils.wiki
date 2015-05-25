## Index

- [string_or_default](#string_or_default)
- [force_non_negative_int](#force_non_negative_int)
- [wrap_if_string](#wrap_if_string)
- [to_type](#to_type)
- [to_string](#to_string)

## Details

### string_or_default

`string string_or_default(mixed $var, string $default)`
- Return `$var` if `$var` is `string`, otherwise `$default`.
- Notice: If both `$var` and `$default` are not `string`, this function returns the empty string.
- Example:
```php
var_dump(string_or_default('string', 'default')); // => string
var_dump(string_or_default(10000000, 'default')); // => default
var_dump(string_or_default(10000000, 100000000)); // => (empty string)
```

### force_non_negative_int

`int force_non_negative_int(mixed $var)`
- Return `$var` if `$var` is `integer` and greater than or equal to `0`, otherwise `0`.
- Example:
```php
var_dump(force_non_negative_int( 0)); // => 0
var_dump(force_non_negative_int(-1)); // => 0
var_dump(force_non_negative_int('')); // => 0
```

### wrap_if_string

`mixed wrap_if_string(mixed $var)`
- Return `'"' . $var . '"'` if `$var` is `string`, otherwise `$var`.
- Example:
```php
var_dump(wrap_if_string('string')); // => "string"
var_dump(wrap_if_string(10000000)); // => 10000000
```

### to_type

`string to_type(mixed $var)`
- Return the type of `$var`'s value.
- Notice: Excluding `NULL`, `double`, `object` and `unknown type`, equal to `gettype()`.
- Example:
```php
var_dump(to_type(null)             ); // => null
var_dump(to_type(1.01)             ); // => float
var_dump(to_type(new Exception(''))); // => Exception (That is class name!)
# "unknown type" => "unknown"
```

### to_string

`string to_string(mixed $var)`
- Return the string which expresses `$var` as `string`.
- Notice: In case `NULL` or `unknown type`, equal to [to_type()](#to_type)
- Example:
```php
var_dump(to_string(true)             ); // => true
var_dump(to_string(false)            ); // => false
var_dump(to_string(1)                ); // => 1
var_dump(to_string(1.0)              ); // => 1.0
var_dump(to_string('string')         ); // => string
var_dump(to_string([ ])              ); // => []
var_dump(to_string([1])              ); // => array
var_dump(to_string(new Exception(''))); // => object of Exception

# After run below line, 'to_string.txt' file is created!
var_dump(to_string(fopen('to_string.txt', 'w'))); // => resource <stream> #1
# There is some possibility of Resource ID not equal to "1")
```