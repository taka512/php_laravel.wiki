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