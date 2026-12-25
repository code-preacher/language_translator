# English to Edo Translator

Translates English words into Edo using a stored dictionary.

## Features

- Users register, translate words and send suggestions
- Admins manage words, users and suggestions

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/language_translator.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `translator` and import `sql/translator.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `config.php`.
6. Start Apache and MySQL, then open `http://localhost/language_translator/`.

## Database tables

`admin_login`, `forgotten_password`, `suggestion`, `translation`, `user_login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `sql/` | Database file |
| `user/` | User pages |
