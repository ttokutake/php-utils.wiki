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
- Call `$file` from the position of the script using this function.
- Notice: Excluding not to create gloval variables, enable to use as same as `require_once __DIR__ . DIRECTORY_SEPARATOR . $file`.
- Example:
```php
require_relative('..' . DIRECTORY_SEPARATOR . 'library.php');
```

### in_z

### is_odd

### is_even

### between

### incremental_range

### decremental_range

### reverse_closure