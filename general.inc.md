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
require_relative('..' . DIRECTORY_SEPARATOR . 'library.php');
```

### in_z

`bool in_z(mixed $num)`

### is_odd

`bool is_odd(mixed $num)`

### is_even

`bool is_even(mixed $num)`

### between

`bool between(mixed $var, mixed $min, mixed $max)`

### incremental_range

`array incremental_range(int $first, int $last)`

### decremental_range

`array decremental_range(int $first, int $last)`

### reverse_closure

`Closure reverse_closure(Closure $closure, int $argc = 1)`