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

## where()

```
App\Model::where('id',1)
=> Illuminate\Database\Eloquent\Builder {#462}
```

## all()

```
App\Model::all()
=> Illuminate\Database\Eloquent\Collection
```

## join

```
Hoge::query()
    ->join('companys', 'storage_pricings.company_id', '=', 'companys.id')
    ->where('companys.code', $companyCode)
    ->get()
    ->first();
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