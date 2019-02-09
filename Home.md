## Bienvenido a la wiki de slimapp-artisan!
Front-end de la herramienta **Artisan Web** que se incluye en el proyecto **SlimApp**. Proporciona una serie de comandos útiles que pueden ayudarlo mientras construye su aplicación. Los comandos de Artisan disponibles son:

- [make:model](make_model)
- [make:controller](make_controller)
- [make:middleware](make_middleware)
- [make:rule](make_validation) (validation, exception)
- [make:migration](make_migration)
- [make:seeder](make_seeder)
- [route:list](route_list)
- [migrate:install](migrate_install)
- [migrate](migrate)
- [migrate:rollback](migrate_rollback)
- [migrate:reset](migrate_reset)
- [migrate:refresh](migrate_refresh)
- [migrate:fresh](migrate_fresh)
- [db:seed](db_seed)

#### Pantalla Principal
![Config](img/01-menu.png)

Configuración de opciones generales:

- Crear rutas con formato **Slim** (`$app->resource`) o **Facade** (`Route::resource`) en el archivo `routes.php` al crear controller tipo resource *(No implementado)*.
- Permitir o no que se autocompleten los nombres de las clase según el tipo.
- Mostrar resultados vista terminal para comandos **make** (para migraciones siempre es en modo terminal).