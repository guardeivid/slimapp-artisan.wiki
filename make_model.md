## Make Model

Comando para crear una clase de modelo Eloquent rápidamente. Con varias propiedades personalizables.
(No incluye todas las opciones disponibles del modelo Eloquent, consulte la [documentación](https://laravel.com/docs/5.7/eloquent) para más información).

![Model](img/02-model.png)

Los modelos se colocan dentro del directorio `app\Models`, pero se pueden colocar en cualquier lugar que sea auto-cargado de acuerdo con el archivo composer.json. Todos los modelos Eloquent heredan de la clase  `Illuminate\Database\Eloquent\Model`.

Para crear un modelo Eloquent ingresar el nombre del modelo, automáticamente se mostrará el comando que se ejecutará.

### Opciones

También se puede crear un controller `--controller`, especificar si el controller es de tipo resource `--resource`, crear una migration `--migration` seleccionando individualmente la opción correspondiente.

![Model](img/03-model.png)

En caso que se de desee crear todas las clases mencionadas se puede seleccionar la opción *Generar una migration, resource controller para el modelo* `--all`.

En caso de que el modelo represente a una tabla intermedia pivot, se puede seleccionar ésta opción `--pivot`.

Si la clase ya existe se puede sobreescribir `--force`.

![Model](img/04-model.png)

Por defecto el modelo generado es plano, o sea no tiene ninguna personalización.

Ejemplo al crear modelo *User*.
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    //
}
```

### Personalización del modelo
También se puede des-seleccionar la opción y personalizar diferentes opciones:

- Nombre de la tabla `--table=users`
```php
    protected $table = 'users';
```

#### Clave Primaria
- Nombre del campo clave primaria `--pk=id`
```php
    protected $primaryKey = 'id';
```

- Si la clave primaria es o no autoincremental `--no-incrementing`
```php
    public $incrementing = false;
```

- Si la clave primaria es de tipo `int` o `string`, `--keytype=string`
```php
    protected $keyType = 'string';
```
![Model](img/05-model.png)

- Las opciones de clave primaria se pueden generar automáticamente `--autopk`
> Es necesario que la tabla ya exista previamente en la base de datos configurada!

![Model](img/06-model.png)

#### Timestamps
- Si la tabla contiene campos de marca de tiempo o no `--no-timestamps`
```php
    public $timestamps = false;
```

- Si utiliza timestamps, nombre del campo **created_at** `--created_at=created_at`
```php
    const CREATED_AT = 'created_at';
```

- Si utiliza timestamps, nombre del campo **updated_at** `--updated_at=updated_at`
```php
    const UPDATED_AT = 'updated_at';
```

- Si el modelo utiliza **SoftDeletes** `--soft`

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class User extends Model
{
    use SoftDeletes;
```

![Model](img/07-model.png)

#### Asignación Masiva
- Lista de los campos permitidos (separados por comas) para que sean rellenados `--fillable=name,email`
```php
    protected $fillable = ['name', 'email'];
```

- O sino un lista de los campos no permitidos (separados por comas) a ser rellenados `--guarded=password`. Por defecto son todos **\***
```php
    protected $guarded = ['password'];
```

- Se puede generar automáticamente la propiedad *$fillable* `--autofill`. Con todos los campos de la tabla.
> Es necesario que la tabla ya exista previamente en la base de datos configurada!

![Model](img/08-model.png)
