# Naming conventions

## General conventions
- Code must be visually clear and easy to read. Use blank lines to separate logical blocks of code.
- Leave a blank line before every `return` statement.
- Code style must follow the format enforced by Laravel Pint.

### Backend folders
- Backend folders should use **PascalCase**.

### Backend files
Files created for controllers, models, interfaces, providers, utilities, requests, and other backend-related classes should use **PascalCase**.

### Frontend folders and view files
Frontend folders inside `resources/views` should use **camelCase**.
View file names should use **lowercase** and be descriptive of their purpose. If needed, use **camelCase** for multiple words. 

Examples:
- `resources/views/home`
- `resources/views/office`
- `resources/views/phoneRequest`
- `index.blade.php`
- `create.blade.php`
- `viewMapLocations.blade.php`

### Variables
- Variable names should use **camelCase**.

### Functions / Methods
- Function and method names should use **camelCase**.

### Classes
- Class names should use **PascalCase**.

### Models and database
- Model class names should use **PascalCase**.
- Database table names should use **snake_case** and be written in plural form.
- Database column names should use **snake_case**.

### Additional conventions
- Controllers should use **PascalCase** and end with `Controller`.
- Form Requests should use **PascalCase** and end with `Request`.
- Seeders should use **PascalCase** and end with `Seeder`.
- Factories should use **PascalCase** and end with `Factory`.
- Environment variables should use **UPPER_SNAKE_CASE**.
- Migration files should always be created using Laravel's helper command. For example, when creating a migration, use `php artisan make:migration create_[table_name]_table`, with `table_name` following the established naming convention.
- Translation keys must use **camelCase**.

## Summary

### PascalCase
- Backend folders
- Backend files
- Classes
- Models

### snake_case
- Database tables
- Database columns

### camelCase
- Frontend folders
- Variables
- Functions / Methods
- View files with multiple-word names
- Translation keys

### lowercase
- Standard view file names such as `index.blade.php`, `create.blade.php`, `show.blade.php`, and `edit.blade.php`

# Naming rules

- Variable names should always be descriptive. Anyone reading the code should understand what kind of information is stored just by reading the variable name.
- Use singular names for variables that store a single item, and plural names for variables that store multiple items.
- Avoid abbreviations whenever possible. Use complete and meaningful words.
- Function and method names should be descriptive enough to make additional comments unnecessary in simple cases.
- Folder names should follow the established convention and represent their purpose clearly.
- View names should describe the action performed on that page. For example:
  - `index.blade.php` for the main page of a section
  - `create.blade.php` for a creation form
  - `show.blade.php` for displaying a specific item
  - `edit.blade.php` for updating an existing item

# Frontend distribution

- Each module or resource should have its own folder inside `resources/views`.
- For example:
  - `resources/views/home`
  - `resources/views/office`
  - `resources/views/phone`
- Inside each folder, every related view should be stored with a descriptive name.
- The main view of a module should be named `index.blade.php`.
- Additional views should be named according to their purpose, such as `create.blade.php`, `show.blade.php`, or `edit.blade.php`.

# Route naming

Use the resource controller structure shown in the reference image as a guide for organizing route purpose and naming.

## Route definition format

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/e88c679a-9b08-4145-910b-141325f97e14" />

Naming a route should go as shown

```php
Route::[verb]('[web/route]', [ControllerName::class, 'methodName'])->name('[resourceName].[actionName]');
```
- [verb]: The HTTP verb used by the route, such as get, post, patch, or delete.
- [web/route]: The URI path of the route.
- [resourceName]: The name of the module or resource.
- [actionName]: The controller action associated with the route, such as index, create, store, show, edit, update, or destroy.

## Example
```php
Route::get('phones', [PhoneController::class, 'index'])->name('phones.index');
Route::get('phones/create', [PhoneController::class, 'create'])->name('phones.create');
Route::post('phones', [PhoneController::class, 'store'])->name('phones.store');
Route::get('phones/{id}', [PhoneController::class, 'show'])->name('phones.show');
Route::get('phones/{id}/edit', [PhoneController::class, 'edit'])->name('phones.edit');
Route::put('phones/{id}', [PhoneController::class, 'update'])->name('phones.update');
Route::delete('phones/{id}', [PhoneController::class, 'destroy'])->name('phones.destroy');
```

In this case:

- The route URI uses phones
- The route name uses phones.*
- The controller is PhoneController
- The views should be located in resources/views/phone

## Consistency rule

The resource name used in the URI and the route name must match the module naming used in the views and controller responsibility.

**Correct example:**
- URI: phones/create
- Route name: phones.create
- View path: resources/views/phone/create.blade.php

# Laravel Pint
Before requesting a merge request, always run `./vendor/bin/pint`.