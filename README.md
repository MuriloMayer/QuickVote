# QuickVote

QuickVote is a Laravel application for creating polls, managing their
options and recording votes. It includes user registration and login,
a paginated poll list and a view of the votes for each option.

## Features

- Create polls with a title, start date, end date and at least three options.
- Add or remove options while preparing a poll.
- Browse a paginated list of polls.
- Register an account, sign in and view poll options and vote counts.

## Tech stack

- PHP and Laravel
- MySQL, as configured in the example environment file
- Blade templates, JavaScript and SCSS
- Laravel Mix for frontend assets

See `composer.json` and `package.json` for the declared dependencies.

## Getting started

You will need PHP, Composer, Node.js, npm and a MySQL database. The
project declares PHP `^8.0` and Laravel `^9.0`.

1. Clone the repository:

   ```bash
   git clone https://github.com/MuriloMayer/QuickVote.git
   cd QuickVote
   ```

2. Install PHP dependencies and create an environment file:

   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   ```

3. Create a local MySQL database and update the `DB_*` values in `.env`
   to match your database configuration.

4. Run the migrations:

   ```bash
   php artisan migrate
   ```

5. Install and build the frontend assets:

   ```bash
   npm install
   npm run dev
   ```

6. Start the application:

   ```bash
   php artisan serve
   ```

   Open the local address shown in the terminal.

## Limitations

QuickVote is a prototype and is not suitable for elections or other
high-stakes voting.

- The browser uses local storage to discourage repeat voting, but the
  server does not enforce one vote per user.
- Saving changes to a poll resets the vote counts of the options
  processed by the update.
- Authentication and authorization around poll creation, editing and
  voting need further review before public use.
- The interface and validation messages are in Portuguese.

## Project

GitHub: [MuriloMayer](https://github.com/MuriloMayer)
