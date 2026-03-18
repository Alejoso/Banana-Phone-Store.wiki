# Programming rules

## General aspects
- All classes must follow the **Single Responsibility Principle**.
- The project must follow the **Dependency Inversion Principle** whenever applicable.
- Imports must always be declared at the top of the file.
- Debugging functions such as `dd()`, `dump()`, `var_dump()`, `print_r()`, `echo`, and `print` must not be left in committed code.
- All code must be formatted with Laravel Pint before requesting a merge request by running `./vendor/bin/pint`.

## Frontend collaboration rules

- Inside each folder, every related view should be stored with a descriptive name.
- The main view of a module should be named `index.blade.php`.
- Additional views should be named according to their purpose, such as `create.blade.php`, `show.blade.php`, or `edit.blade.php`.
- The file `resources/views/layouts/app.blade.php` must not be modified.
- Shared layout files must remain stable during feature development to avoid unnecessary merge conflicts.
- If a change to `app.blade.php` is absolutely necessary, it must be discussed with the team first.

### Frontend distribution
- Each module or resource should have its own folder inside `resources/views`.
- For example:
  - `resources/views/home`
  - `resources/views/office`
  - `resources/views/phone`

## HTML simplicity rule
- Views must keep the HTML structure simple and focused on functionality.
- During feature development, do not spend time adding detailed styling or visual improvements.
- Avoid adding custom CSS, inline styles, animations, or unnecessary frontend complexity.

## Temporary frontend priority
- While features are being developed in parallel, the team must prioritize functional and minimal Blade views.
- Visual refinements and style unification should be handled after the main functionality has been integrated.

## Controllers
- Controllers must only coordinate the flow of the request and delegate work to other classes.
- Controllers must not contain business logic.
- Controllers must not contain raw SQL queries.
- Controllers must not print output using `echo`, `print`, `dd()`, or similar debugging functions.
- Data passed from controllers to views must use an associative array called `$viewData`.
- Messages such as confirmation or error notifications must be sent using `session()->flash()`.
- Controllers must return a view, redirect, JSON response, or another valid Laravel response type.

## Models
- Every model must represent a database table and define its relationships clearly.
- Models must follow the project convention for attribute access.
- The primary key must not have a setter.
- Every model must include a comment describing the main attributes used in the class.

Example:
```php
/**
 * PRODUCT ATTRIBUTES
 * $this->attributes['id'] - int - contains the product primary key (id)
 * $this->attributes['description'] - string - contains the comment description
 * $this->product - Product - contains the associated Product
 */
```
## Views
- All views must be **Blade** views.
- All views must extend the main layout `app`, unless there is a justified exception approved by the team.
- Raw PHP must not be written inside views.
- Views must not contain business logic.
- Views must not execute database queries.
- Required relationships must be loaded before rendering the view to avoid unnecessary queries.
- Attributes must be accessed via getters.

## Interfaces
- Interfaces must define contracts for the classes that implement them.
- Interfaces must only declare method signatures and must not contain implementations.

## Helpers
- Helper classes must implement an interface when they are used through dependency injection.
- Helpers must contain reusable support logic and must not take over controller responsibilities.

## Providers
- Service providers must define how Laravel resolves interface-to-class bindings for dependency injection.

## Requests
- Form Request classes must be responsible for request validation.
- Validation rules should not be placed directly inside controllers when a dedicated Request class can be used.

## Routes

### General aspects
- Every route must be associated with a controller action.
- Routes must only define routing behavior.
- Routes must not contain business logic.
- Routes must use the appropriate HTTP verb for the intended action.
- Route names must follow the naming conventions defined in the corresponding documentation page.

### Route naming

Use the resource controller structure shown in the reference image as a guide for organizing route purpose and naming.

### Route definition format

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/08f37d7c-13b7-457b-b7a0-4f1b4fe582b0" />

Naming a route should go as shown

```php
Route::[verb]('[web/route]', 'App\Http\Controllers\ControllerName@methodName')->name('[resourceName].[actionName]');
```
- [verb]: The HTTP verb used by the route, such as get, post, patch, or delete.
- [web/route]: The URI path of the route.
- [resourceName]: The name of the module or resource.
- [actionName]: The controller action associated with the route, such as index, create, store, show, edit, update, or destroy.

#### Example
```php
Route::get('phones', 'App\Http\Controllers\PhoneController@index')->name('phones.index');
Route::get('phones/create', 'App\Http\Controllers\PhoneController@create')->name('phones.create');
Route::post('phones', 'App\Http\Controllers\PhoneController@store')->name('phones.store');
Route::get('phones/{id}', 'App\Http\Controllers\PhoneController@show')->name('phones.show');
Route::get('phones/{id}/edit', 'App\Http\Controllers\PhoneController@edit')->name('phones.edit');
Route::put('phones/{id}', 'App\Http\Controllers\PhoneController@update')->name('phones.update');
Route::delete('phones/{id}', 'App\Http\Controllers\PhoneController@destroy')->name('phones.destroy');
```

In this case:

- The route URI uses phones
- The route name uses phones.*
- The controller is PhoneController
- The views should be located in resources/views/phone

### Consistency rule

The resource name used in the URI and the route name must match the module naming used in the views and controller responsibility.

**Correct example:**
- URI: phones/create
- Route name: phones.create
- View path: resources/views/phone/create.blade.php

## Translations and project texts
- All user-visible texts in the project must be stored inside `resources/lang/`.
- Texts must not be hardcoded directly in views, controllers, or components.

### Folder structure
```text
resources/
└── lang/
    ├── en/
    │   ├── messages.php
    │   ├── validation.php
    │   └── auth.php
    └── es/
        ├── messages.php
        ├── validation.php
        └── auth.php
```
### Rules
- `en/` contains English translations.
- `es/` contains Spanish translations.
- General interface texts should be stored in `messages.php`.
- Validation texts should be stored in `validation.php`.
- Authentication texts should be stored in `auth.php`.
- Translation keys must use **camelCase**.
- New translation files may be added if a module requires better organization.

### Example
#### `resources/lang/en/messages.php`
```php
<?php

return [
    'createPhone' => 'Create phone',
    'saveButton' => 'Save',
    'backButton' => 'Back',
    'phoneCreatedSuccessfully' => 'Phone created successfully',
];
```

#### `resources/lang/es/messages.php`
```php
<?php

return [
    'createPhone' => 'Crear teléfono',
    'saveButton' => 'Guardar',
    'backButton' => 'Volver',
    'phoneCreatedSuccessfully' => 'Teléfono creado correctamente',
];
```

### Usage example in Blade
```blade
<h1>{{ __('messages.createPhone') }}</h1>
<button>{{ __('messages.saveButton') }}</button>
<a href="{{ route('phones.index') }}">{{ __('messages.backButton') }}</a>
```

### Usage example in controllers
```php
return back()->with('success', __('messages.phoneCreatedSuccessfully'));
```

## Team rule
- If a teammate pushes code that does not follow the rules defined in this page or in the programming style documentation, they are going to be referred to this documentation and asked to correct the code accordingly.