## find

```
App\Model::find(1)
```
Modelの戻り値

## get()

```
App\Model::where('id',1)->get()
=> Illuminate\Database\Eloquent\Collection
```

## first()

```
App\Model::where('id',1)->first() 
Model
```

## count()

```
App\Model::where('name','hoge')->count();
```

## select

```
        $query = BillAdjustment::query()
            ->selectRaw('bill_adjustments.*');
```

## where

### where()

```
App\Model::where('id',1)
=> Illuminate\Database\Eloquent\Builder {#462}
```

### whereIn

```
User::whereIn('id', [1, 2, 3])->get()
```


## all()

```
App\Model::all()
=> Illuminate\Database\Eloquent\Collection
```

## join

```
App\Model::query()
    ->join('companys', 'storage_pricings.company_id', '=', 'companys.id')
    ->where('companys.code', $companyCode)
    ->get()
    ->first();
```

## crud

### update

```
App\Model::where('active', 1)
          ->where('destination', 'San Diego')
          ->update(['delayed' => 1]);
```

### delete


```
App\Model::where('active', 0)->delete();
```

## relation

### 1to1 

親テーブル側

```
    public function user()
    {
        return $this->hasOne(Users::class, 'user_id', 'id'););
    }
```

子テーブル側

```
public function history()
{
    return $this->belongsTo(User::class, 'users', 'id');
}
```


### 1toMany

```
    public function comments()
    {
        return $this->hasMany(Comment::class);
    }
```


# DB


```php
use DB;
DB::transaction(function () use ($saveTime, $companyIds) {
    Hoge::with('company')
      >where(function ($query) {
        $query->whereNull('payment_method');
      })
      ->whereIn('company_id', $companyIds)
      ->get()
      ->filter(function (UserPayment $userPayment) {
        return $userPayment->company->canPrepayment();
      })
      ->each(function (UserPayment $userPayment) use ($saveTime) {
        $userPayment->save();
      });
});
```