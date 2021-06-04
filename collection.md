## 生成

```php
$collection = collect([1, 2, 3]);
// Illuminate\Support\Collection
```

## each

```php
eachメソッドはコレクションのアイテムを繰り返しで処理し、コールバックに各アイテムを渡します。

$collection->each(function ($item, $key) {
    //
});
アイテム全体への繰り返しを停止したい場合は、falseをコールバックから返してください。

$collection->each(function ($item, $key) {
    if (/* 条件 */) {
        return false;
    }
});
```

## map|reject


```php
$collection = collect(['taylor', 'abigail', null])->map(function ($name) {
    return strtoupper($name);
})
->reject(function ($name) {
    return empty($name);
});
```

## chunk

```php
$collection = collect([1, 2, 3, 4, 5, 6, 7]);

$chunks = $collection->chunk(4);

$chunks->toArray();

// [[1, 2, 3, 4], [5, 6, 7]]
```



## first
## reduce

## pluck

```
$collection = collect([
    ['id' => 1, 'name' => 'ジャック鈴木'],
    ['id' => 2, 'name' => 'Umichiko]
]);

// nameの値だけを取得できる。
$collection->pluck("name"));

// キーがidでバリューがnameのコレクションを生成
$collection->pluck("name", "id")

// キーがidでバリューに全データが入ったコレクションを生成
$collection->pluck(null, "id")
```
