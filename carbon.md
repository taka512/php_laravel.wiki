## Carbon

### time()と同じ値を取得したい場合

```php
Carbon::now()->timestamp
```

### テストの現在時刻を変更したい場合

```php
Carbon::setTestNow(Carbon::create(2021, 04, 01, 12, 0, 0));
or
Carbon::setTestNow(Carbon::parse('2021-04-01 00:00:00'));
or
Carbon::setTestNow(Carbon::create(2018, 01, 01, 12, 00, 0));
```

### formatしたい場合

```php
$carbon = Carbon::parse('2021/04/01')
$carbon->format('Y/m/d');
```

### 各種相対日付の取得

```php
// 今
Carbon::now();
// 今日
Carbon::today();
// 週初め
Carbon::now()->startOfweek();
// 月曜
Carbon::parse('Monday this week');
// 月末
Carbon::now()->endOfMonth()
// 先月末
Carbon::parse('- 1 month')->endOfMonth()
```