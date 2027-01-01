# Personal Portfolio Website

A modern personal portfolio website built with Laravel as the backend and React with Inertia.js as the frontend. The design follows an Awwwards-inspired creative direction with smooth layouts, bold visual sections, and parallax-style concepts.

## Tech Stack

1. Backend: PHP 8.5, Laravel 13
2. Frontend: React 19, Inertia.js, Vite 8
3. Styling: Tailwind CSS 4
4. Animations: Framer Motion
5. Database: SQLite for development

## Features

1. Inertia.js SPA with React components rendered through Laravel routes
2. Animated homepage with Hero, About, Projects, and Contact sections
3. Custom cursor and scroll progress UI
4. Responsive layout built with Tailwind 4
5. Clean Laravel MVC project structure
6. Privacy and Terms pages
7. Awwwards-style design direction with smooth visual sections

## Project Structure

1. `routes/web.php` handles Laravel routes that render Inertia pages
2. `resources/js/pages/` holds React page components (Home, Privacy, Terms)
3. `resources/js/components/` holds layout, section, and UI components
4. `resources/css/` holds the Tailwind entry and theme/globals styles
5. `app/Http/Middleware/HandleInertiaRequests.php` is the Inertia middleware

## Development

1. Run `composer install`
2. Run `npm install`
3. Run `cp .env.example .env`
4. Run `php artisan key:generate`
5. Run `touch database/database.sqlite`
6. Run `php artisan migrate`
7. Run `composer run dev`