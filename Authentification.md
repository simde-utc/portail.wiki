# Authentification

Le système d'authentification est modulaire.
Chaque type d'authentification est décrit dans `config/auth.php`, dans le tableau `services`.

## Déclaration du système

Chaque système d'authentification est déclaré dans `config/auth.php => services` de la façon suivante :
```php
'services' => [
	'nom_du_système' => [
		'class' => App\Services\Auth\ClasseDuService::class,
		'model' => App\Models\AuthModele::class,
	],
	// ...
],
```

`class` correspond au service d'authentification et `model` au modèle.

## Service d'authentification parent

Situé dans `app/Services/Auth/AuthService.php`, il s'agit d'une classe abstraite dont doivent hériter chaque service d'authentification.

Les méthodes `abstract` doivent être héritées et modifiées par le service fils, elles sont décrites dans la section suivante.
Ses méthodes sont :
- public function logout(Request $request) {


## Service d'authentification parent

Les méthodes et attributs à hériter sont :
- `public function showLoginForm()`
- `abstract function login(Request $request)`

## Table et Model

Dans `app/Models/Auth`

Doit contenir un timestamp `last_login_at`
