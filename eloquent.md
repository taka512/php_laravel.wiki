## find

```sql
App\Model::find(1)
```
Modelの戻り値

## get()

```sql
App\Model::where('id',1)->get()
=> Illuminate\Database\Eloquent\Collection
```

## first()

```sql
App\Model::where('id',1)->first() 
Model
```

## count()

```sql
App\Model::where('name','hoge')->count();
```

## where()

```sql
App\Model::where('id',1)
=> Illuminate\Database\Eloquent\Builder {#462}
```

## all()

```sql
App\Model::all()
=> Illuminate\Database\Eloquent\Collection
```

## join

```sql
App\Model::query()
    ->join('companys', 'storage_pricings.company_id', '=', 'companys.id')
    ->where('companys.code', $companyCode)
    ->get()
    ->first();
```

## update

```
App\Model::where('active', 1)
          ->where('destination', 'San Diego')
          ->update(['delayed' => 1]);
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