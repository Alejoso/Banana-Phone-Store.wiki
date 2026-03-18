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

# Laravel Pint
Before requesting a merge request, always run `./vendor/bin/pint`.