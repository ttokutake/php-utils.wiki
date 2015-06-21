## Index

- [require_relative](#require_relative)
- [in_z](#in_z)
- [is_odd](#is_odd)
- [is_even](#is_even)
- [between](#between)
- [incremental_range](#incremental_range)
- [decremental_range](#decremental_range)
- [reverse_closure](#reverse_closure)

## Details

### require_relative

`void require_relative(string $file)`
- Load `$file` from the position of the script using this function.
- Notice: Excluding not to create gloval variables, enable to use as same as `require_once __DIR__ . DIRECTORY_SEPARATOR . $file`.
- Example:
```php
require_relative(create_path('..', 'path', 'to', 'file.php'));
```

### in_z

`bool in_z(mixed $num)`
- Judge if `$num` is in integer numbers.
- Example:
```php
var_dump(in_z('2.0000')); // => true
var_dump(in_z('2.0001')); // => false
```

### is_odd

`bool is_odd(mixed $num)`
- Judge if `$num` is odd.
- Example:
```php
var_dump(is_odd('1.0000')); // => true
var_dump(is_odd('2.0000')); // => false
```

### is_even

`bool is_even(mixed $num)`
- Judge if `$num` is even.
- Example:
```php
var_dump(is_even('2.0000')); // => true
var_dump(is_even('1.0000')); // => false
```

### between

`bool between(mixed $var, mixed $min, mixed $max)`
- Judge if `$var` is in the range between `$min` and `$max`.
- Example:
```php
var_dump(between(0, -1, 1)); // => true
var_dump(between(0,  1, 2)); // => false
var_dump(between('2015-03-01', '2015-02-29', '2015-03-31')); // => true
```

### incremental_range

`array incremental_range(int $first, int $last, int $step = 1)`
- Return the incrementally sequel integer values from `$first` to `$last`.
- Notice: If `$step` is not positive integer, throw DomainException.
- Example:
```php
var_dump(incremental_range(0, -1)); // => []
var_dump(incremental_range(0,  0)); // => [0]
var_dump(incremental_range(0,  2)); // => [0, 1, 2]

var_dump(incremental_range(0, 2, 2)); // => [0, 2]
var_dump(incremental_range(0, 2, 3)); // => [0]
```

### decremental_range

`array decremental_range(int $first, int $last, int $step = 1)`
- Return the decrementally sequel integer values from `$first` to `$last`.
- Notice: If `$step` is not positive integer, throw DomainException.
- Example:
```php
var_dump(decremental_range(0,  1)); // => []
var_dump(decremental_range(0,  0)); // => [0]
var_dump(decremental_range(0, -2)); // => [0, -1, -2]

var_dump(decremental_range(0, -2, 2)); // => [0, -2]
var_dump(decremental_range(0, -2, 3)); // => [0]
```

### reverse_closure

`Closure reverse_closure(Closure $closure, int $argc = 1)`
- Return `Closure` of the negation for `$closure`.
- Notice: `$argc` must be in `[1, 2, 3]`.
- Example:
```php
$not_int = reverse_closure('is_int');
var_dump($not_int(1.0)); // => true

$not_in_array = reverse_closure('in_array', 2);
var_dump($not_in_array(0, [1, 2, 3])); // => true
```