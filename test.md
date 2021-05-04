

## testデータ作成

定義箇所

```php
<?php

use Faker\Generator as Faker;

$factory->define(App\User::class, function (Faker $faker) {
    static $password;

    return [
        'name' => $faker->name,
        'email' => $faker->unique()->safeEmail,
        'password' => $password ?: $password = bcrypt('secret'),
        'remember_token' => str_random(10),
    ];
});
```

利用箇所

```php
// データベースに保存しない
$user = factory(App\User::class)->make()
// データベースに保存
$user = factory(App\User::class)->create()