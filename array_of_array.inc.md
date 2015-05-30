## Index

- [aoa_set](#aoa_set)
- [aoa_unset](#aoa_unset)
- [aoa_collect](#aoa_collect)
- [aoa_transpose](#aoa_transpose)
- [aoa_values](#aoa_values)
- [aoa_sum](#aoa_sum)
- [aoa_map](#aoa_map)
- [aoa_reduce](#aoa_reduce)
- [aoa_filter](#aoa_filter)
- [aoa_sort](#aoa_sort)
- [aoa_associate](#aoa_associate)

## Details

### aoa_set

`array aoa_set(array $aoa, array $keys, mixed $value)`
- Return the array set `$value` at `key1 => [key2 => ...]`.
- Example:
```php
var_dump(aoa_set([], ['VAIO Z', 'spec', 'cpu'], 'Core i7-5557U 3.10 GHz'));
// => [
//       'VAIO Z' => [
//          'spec' => [
//             'cpu' => 'Core i7-5557U 3.10 GHz',
//          ]
//       ]
//    ]
```

### aoa_unset

`array aoa_unset(array $aoa, array $keys)`
- Return the array unset the value at `key1 => [key2 => ...]`.
- Example:
```php
$array = ['db' => ['primary' => 1, 'secondary' => 2]];
var_dump(aoa_unset($array, ['test', 'secondary'])); // => ['db' => ['primary' => 1]]
```

### aoa_collect

`array aoa_collect(array $aoa, mixed $key)`
- Return the array whose element has `$key` as key in `$aoa`.
- Example:
```php
$array = [
   'main' => [
      'title'   => 'who am i',
      'authors' => ['A']     ,
   ],
   'subs' => [
      ['title' => 'who are you', 'authors' => ['B', 'C']],
      ['title' => 'what is it' , 'authors' => ['D'     ]],
   ],
];
var_dump(aoa_collect($array, 'authors')); // => [['A'], ['B', 'C'], ['D']]
```

### aoa_transpose

`array aoa_transpose(array $matrix)`
- Return the transposed matrix.
- Example:
```php
$matrix = [
   [1, 2, 3],
   [4, 5, 6],
];
var_dump(aoa_transpose($matrix));
// => [
//       [1, 4],
//       [2, 5],
//       [3, 6],
//    ]
```

### aoa_values

`array aoa_values(array $aoa, mixed $key)`

### aoa_sum

`mixed aoa_sum(array $aoa, mixed $key)`

### aoa_map

`array aoa_map(array $aoa, mixed $key, Closure $closure)`

### aoa_reduce

`mixed aoa_reduce(array $aoa, mixed $key, Closure $closure, mixed $initial)`

### aoa_filter

`array aoa_filter(array $aoa, mixed $key, Closure $closure)`

### aoa_sort

`array aoa_sort(array $aoa, mixed $key, int $order = SORT_ASC, int $option = SORT_REGULAR)`

### aoa_associate

`array aoa_associate(array $aoa, mixed $key)`