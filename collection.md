Eloquentの配列である「Illuminate\Support\Collection」の利用方法についてまとめ

[マニュアル](https://readouble.com/laravel/8.x/ja/collections.html)を参考に各機能をカテゴリ分類

## 生成

配列から「Collection」クラスを生成

```php
$collection = collect([1, 2, 3]);
```

## 出力

### dump: コレクションの内容を見やすい形式で標準出力へ出力

```php
$collection->dump();
```

## 拡張

### macro: メソッドを追加

```php
Collection::macro('toUpper', function () {
    return $this->map(function ($value) {
        return Str::upper($value);
    });
});
$upper = $collection->toUpper();
```

## リスト操作

### each

```php
eachメソッドはコレクションのアイテムを繰り返しで処理し、コールバックに各アイテムを渡します。

$collection = $collection->each(function ($item, $key) {
    //
});
アイテム全体への繰り返しを停止したい場合は、falseをコールバックから返してください。

$collection->each(function ($item, $key) {
    if (/* 条件 */) {
        return false;
    }
});
```

### map|reject


```php
$collection = collect(['taylor', 'abigail', null])->map(function ($name) {
    return strtoupper($name);
})
->reject(function ($name) {
    return empty($name);
});
```

### first
### reduce

### pluck

```
$collection = collect([
    ['id' => 1, 'name' => 'suzu'],
    ['id' => 2, 'name' => 'taka]
]);

// nameの値だけを取得できる。
$collection->pluck("name"));

// キーがidでバリューがnameのコレクションを生成
$collection->pluck("name", "id")

// キーがidでバリューに全データが入ったコレクションを生成
$collection->pluck(null, "id")
```

## 判定

### contains: コレクションに指定アイテム値が含まれているかどうかを判断

```php
$collection = collect([1, 2, 3, 4, 5]);
$collection->contains(function ($value, $key) {
    return $value > 5;
});
// false

// 値が含まれているかどうかを判断
$collection = collect(['name' => 'Desk', 'price' => 100]);
$collection->contains('Desk');
// true
$collection->contains('New York');
// false


// キー／値ペアを指定する場合
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 100],
]);
$collection->contains('product', 'Bookcase');
// false

// 厳密な比較(===)する場合
$collection = collect(['name' => 'Desk', 'price' => 100]);
$collection-> containsStrict('Desk');

```

## 変換

### all: 配列に変換

```php
$array = collect([1, 2, 3])->all();
```

### collect: コレクションのコピー

```
$collectionA = collect([1, 2, 3]);
$collectionB = $collectionA->collect();
$collectionB->all();
// [1, 2, 3]
```

## 分割結合

### chunk: コレクション配列を分割

```php
$collection = collect([1, 2, 3, 4, 5, 6, 7]);
$chunks = $collection->chunk(4);
$chunks->all();
// [[1, 2, 3, 4], [5, 6, 7]]

$collection = collect(str_split('AABBCCCD'));
$chunks = $collection->chunkWhile(function ($value, $key, $chunk) {
    return $value === $chunk->last();
});
$chunks->all();
// [['A', 'A'], ['B', 'B'], ['C', 'C', 'C'], ['D']]
```

### collapse: コレクション内の配列を結合

```
$collection = collect([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]);
$collapsed = $collection->collapse();
$collapsed->all();
// [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### concat: 値をコレクションの最後に追加

```php
$collection = collect(['John Doe']);
$concatenated = $collection->concat(['Jane Doe'])->concat(['name' => 'Johnny Doe']);
// ['John Doe', 'Jane Doe', 'Johnny Doe']
```


### combine: 値をキーとして結合

```php
$collection = collect(['name', 'age']);
$combined = $collection->combine(['George', 29]);
// ['name' => 'George', 'age' => 29]
```

## 計算

### avg: 平均を算出

```
$average = collect([
    ['foo' => 10],
    ['foo' => 40]
])->avg('foo');
$average = collect([1, 1, 2, 4])->avg();
```

## 遅延

### LazyCollection

```php
$lazyCollection = LazyCollection::make(function () {
    yield 1;
    yield 2;
    yield 3;
});
$collection = $lazyCollection->collect();
```