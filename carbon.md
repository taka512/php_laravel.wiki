Carbonについてまとめ

## 生成

### 各種相対日付の取得

```php
use Carbon\Carbon;
// 今
Carbon::now();
// 今日
Carbon::today();
// 昨日
Carbon::yesterday();
// 明日
Carbon::tomorrow();
// 週初め
Carbon::now()->startOfweek();
// 月曜
Carbon::parse('Monday this week');
// 月末
Carbon::now()->endOfMonth()
// 先月末
Carbon::parse('- 1 month')->endOfMonth()
```

### 日付formatから生成

```
Carbon::createFromFormat(
    'Y-m-d H:i',
    '2018-01-31 17:00'
);

Carbon::createFromFormat(
    'Y-m-d H:i', 
    '2018-01-31 17:00', 
    'Asia/Tokyo'
);

try {
    $dt = Carbon::createFromFormat('!Y-m', $month)->firstOfMonth();
} catch (Exception $e) { 
    echo "日付は YYYY-MM の形式で指定してください";
}    
```

## 変更

### テストの現在時刻を変更したい場合

```php
Carbon::setTestNow(Carbon::create(2021, 04, 01, 12, 0, 0));
or
Carbon::setTestNow(Carbon::parse('2021-04-01 00:00:00'));
or
Carbon::setTestNow(Carbon::create(2018, 01, 01, 12, 00, 0));
```

## 出力

### time()と同じ値を取得したい場合

```php
Carbon::now()->timestamp
```

### formatしたい場合

```php
$carbon = Carbon::parse('2021/04/01')
$carbon->format('Y/m/d');
```
