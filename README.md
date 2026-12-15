# Personal Task Manager

A Laravel web application for managing personal tasks. You can create, view, search, filter, edit and delete tasks, and the dashboard shows how many tasks are completed and pending.

**Student:** Chanthal Nicasia · **Assignment:** Pg4.5.10

## Built with

- Laravel 13 and PHP 8.3 or newer
- MySQL 8
- Blade templates and Bootstrap 5.3, with custom CSS in `public/css/site.css`

## Setup instructions

You need PHP 8.3 or newer, Composer, and a MySQL server.

1. **Install the PHP packages.** The `vendor` folder is not included, so run this in the project folder:

   ```sh
   composer install
   ```

2. **Create the settings file.** Copy `.env.example` to `.env`, then create the application key:

   ```sh
   cp .env.example .env
   php artisan key:generate
   ```

3. **Create the database.** In MySQL, create an empty database:

   ```sql
   CREATE DATABASE Personal_Task_Manager;
   ```

   Then open `.env` and set `DB_USERNAME` and `DB_PASSWORD` to your MySQL login.

4. **Create the tables.** Choose one option:

   - **Option A, Laravel migrations (recommended):**

     ```sh
     php artisan migrate --seed
     ```

     `--seed` adds 7 example tasks. Leave it out to start with an empty task list.

   - **Option B, import the SQL export:** import `database/export/personal_task_manager.sql` into the `Personal_Task_Manager` database, for example with MySQL Workbench (Server › Data Import) or:

     ```sh
     mysql -u root -p Personal_Task_Manager < database/export/personal_task_manager.sql
     ```

     This creates the tables and adds the tasks saved during development. Do not run the migrations as well.

5. **Start the application:**

   ```sh
   php artisan serve
   ```

   Then open <http://127.0.0.1:8000> in a browser.

## Running the tests

```sh
php artisan test
```

The tests use a temporary in-memory database, so they do not change the MySQL data.

## Where to find the code

| Part | Location |
|---|---|
| Routes | `routes/web.php` |
| Controllers | `app/Http/Controllers/TaskController.php`, `app/Http/Controllers/DashboardController.php` |
| Model | `app/Models/Task.php` |
| Priority and status options | `app/Enums/TaskPriority.php`, `app/Enums/TaskStatus.php` |
| Migrations | `database/migrations/` (the three files with `tasks` in the name) |
| Example tasks | `database/seeders/TaskSeeder.php` |
| Blade templates | `resources/views/layouts/app.blade.php`, `resources/views/dashboard.blade.php`, `resources/views/tasks/` |
| Styles | `public/css/site.css` |
| Tests | `tests/Feature/` |
