## Index

* [withln](#withln)
* [echoln](#echoln)
* [pretty](#pretty)
* [var_detail](#var_detail)
* [print_detail](#print_detail)
* [html_friendly](#html_friendly)
* [hf_echoln](#hf_echoln)
* [hf_pretty](#hf_pretty)
* [hf_var_export](#hf_var_export)
* [hf_print_r](#hf_print_r)

## Details

### withln

`string withln(mixed $var)`
* Return the string stringified from `$var` with a line break.
* Example:
```php
echo withln(1.0); // => 1.0
```

### echoln

`void echoln(mixed $var)`
* Output [withln(`$var`)](#withln).
* Example:
```php
echoln(null); // => null
```

### pretty

`string pretty(mixed $var, string $row_prefix = '')`
* Return the pretty string for `$var`.
* Example:
```php
echo pretty(['one' => 1, 'two' => 2, 'three' => 3], '-');
// => - (count: 3)[
//    -    'one'   => 1,
//    -    'two'   => 2,
//    -    'three' => 3,
//    - ]
```

### var_detail

`string var_detail(mixed $var)`
* Return `var_export($var, true)`.

### print_detail

`string print_detail(mixed $var)`
* Return `print_r($var, true)`.

### html_friendly

`string html_friendly(string $string, bool $comment_out = true)`
* Return the string which wrapped by "\<pre\>" tags.
* Example:
```php
echo html_friendly('with the comment out');
// => <!--<pre>
//    with the comment out</pre>-->
echo html_friendly('without the comment out', false);
// => <pre>
//    without the comment out</pre>
```

### hf_echoln

`void hf_echoln(mixed $var, bool $comment_out = true)`
* Output [html_friendly](#html_friendly)([withln(`$var`)](#withln), `$comment_out`).
* Example:
```php
hf_echoln('with comment out');
// => <!--<pre>
//    with comment out
//    </pre>-->
```

### hf_pretty

`void hf_pretty(mixed $var, bool $comment_out = true)`
* Output [html_friendly](#html_friendly)([pretty(`$var`)](#pretty), `$comment_out`).

### hf_var_export

`void hf_var_export(mixed $var, bool $comment_out = true)`
* Output [html_friendly](#html_friendly)([var_detail(`$var`)](#var_detail), `$comment_out`).

### hf_print_r

`void hf_print_r(mixed $var, bool $comment_out = true)`
* Output [html_friendly](#html_friendly)([print_detail(`$var`)](#print_detail), `$comment_out`).