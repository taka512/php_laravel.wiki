Eloquentの配列である「Illuminate\Support\Collection」の利用方法についてまとめ

[マニュアル](https://readouble.com/laravel/8.x/ja/collections.html)を参考に各機能をカテゴリ分類

## 生成

配列から「Collection」クラスを生成

```php
$collection = collect([1, 2, 3]);
```

## 出力

### dump: コレクションの内容を標準出力へ出力

```php
$collection->dump();
```

### dd: コレクションの内容を標準出力へ出力してスクリプトを停止

```php
$collection->dd();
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

## 比較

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

### diff: コレクションと、他のコレクションか一次元「配列」を値にもとづき比較

```php
$collection = collect([1, 2, 3, 4, 5]);
$collectionDiff = $collection->diff([2, 4, 6, 8]);
// [1, 3, 5]

// キー／値形式のPHP配列を比較
$collection = collect([
    'color' => 'orange',
    'type' => 'fruit',
    'remain' => 6,
]);
$collectionDiff = $collection->diffAssoc([
    'color' => 'yellow',
    'type' => 'fruit',
    'remain' => 3,
    'used' => 6,
]);
// ['color' => 'orange', 'remain' => 6]

// キーで比較
$collection = collect([
    'one' => 10,
    'two' => 20,
    'three' => 30,
    'four' => 40,
    'five' => 50,
]);
$collectionDiff = $collection->diffKeys([
    'two' => 2,
    'four' => 4,
    'six' => 6,
    'eight' => 8,
]);
// ['one' => 10, 'three' => 30, 'five' => 50]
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

## 集計/計算

### avg: 平均を算出

```
$average = collect([
    ['foo' => 10],
    ['foo' => 40]
])->avg('foo');
$average = collect([1, 1, 2, 4])->avg();
```

### count: コレクション内のアイテム数を返す

```php
$collection = collect([1, 2, 3, 4]);
$collection->count();
// 4

// コレクション内の値の出現をカウント
$collection = collect([1, 2, 2, 2, 3]);
$counted = $collection->countBy();
$counted->all();
// [1 => 1, 2 => 3, 3 => 1]

// コレクション内の値の出現をカウントその２
$collection = collect(['alice@gmail.com', 'bob@yahoo.com', 'carlos@gmail.com']);
$counted = $collection->countBy(function ($email) {
    return substr(strrchr($email, "@"), 1);
});
$counted->all();
// ['gmail.com' => 2, 'yahoo.com' => 1]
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