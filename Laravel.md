### Crear carpeta
```
composer create-project laravel/laravel Nombre
```

### Crear controller
```
php artisan make:model Nombre -mcr
```

### Guardar y leer imagenes
```
php artisan storage:link
```

### Clonar laravel
```
composer install
php artisan key:generate
php artisan storage:link
```

### Mail controller
```
php artisan make:mail EnviarMensaje
```

### funciones automaticas
```
composer global require laravel/installer
laravel new ejemplo
php artisan route:list
```

### limpiar cache
```
php artisan cache:clear
```

### PAYPAL
```
composer require paypal/rest-api-sdk-php:*
```

### HTML
```
<link rel="stylesheet" href="{!! asset('css/styles.css') !!}">
<meta name="csrf-token" id="token" content="{{ csrf_token() }}">
<i onclick='window.location="{{url("/logout")}}"'></i>
```