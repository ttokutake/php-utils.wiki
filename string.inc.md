## Index

* [wrap](#wrap)
* [wrap_by_tag](#wrap_by_tag)
* [follow_join](#follow_join)
* [set_jp_encoding](#set_jp_encoding)
* [start_with](#start_with)
* [end_with](#end_with)
* [match_any](#match_any)
* [str_replace_first](#str_replace_first)
* [split_at](#split_at)
* [mb_str_split](#mb_str_split)
* [is_blank](#is_blank)
* [mb_trim](#mb_trim)
* [have_mb_char](#have_mb_char)

## Details

### wrap

`wrap(string $string, string $wrapper)`

* Return the string wrapped by `$wrapper`.
* Example:
```php
var_dump(wrap('regex', '/')); // => /regex/
```

### wrap_by_tag

`wrap_by_tag(string $string, string $tag, string $class = '')`
* Return the string wrapped by html tags.
* Example:
```php
var_dump(wrap_by_tag('hello, world!', 'p'        )); // => <p>hello, world!</p>
var_dump(wrap_by_tag('hello, world!', 'p', 'main')); // => <p class="main">hello, world!</p>
```

### follow_join

`follow_join(string $glue, array $pieces)`
* Return `implode($glue, $pieces) . $glue`.
* Example:
```php
var_dump(follow_join(PHP_EOL, ['one', 'two', 'three']));
// => one
//    two
//    three
```

### set_jp_encoding

`set_jp_encoding(string $encoding = 'UTF-8')`
* Set the character encoding of system and regular expression for Japanese.
* Notice: This function allow 'ISO-8859-1', 'ASCII', 'JIS', 'UTF-8', 'EUC-JP' and 'SJIS' as the first argument.

### start_with

`start_with(string $haystack, string $needle)`

### end_with

`end_with(string $haystack, string $needle)`

### match_any

`match_any(string $haystack, array $needles)`

### str_replace_first

`str_replace_first(string $search, string $replace, string $subject)`

### split_at

`split_at(string $string, int $at)`

### mb_str_split

`mb_str_split(string $string, int $width = 1)`

### is_blank

`is_blank(string $string)`

### mb_trim

`mb_trim(string $string)`

### have_mb_char

`have_mb_char(string $string)`
