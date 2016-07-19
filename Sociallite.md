Sociallite
==========

``` composer require laravel/socialite ```
Documentação [https://github.com/laravel/socialite]


DRIVER OLX
----------

Para usar o driver para oauth na OLX é muito simples, você precisa somente definir
as configurações nos serviços em `config/services.php` adicione no array o dados enviado pela olx

```php
    ...
    'olx' => [
        'client_id' => '[CLIENT ID]',
        'client_secret' => '[CLIENT SECRET]',
        'redirect_uri' => '[URL DE REDIRECT]',
    ],
```