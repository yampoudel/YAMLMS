YamLMS — GitHub Copilot Instructions

Project Overview

YamLMS is a Learning Management System built for high-compliance environments (aged care, disability support, and education) using Laravel 12, PHP 8.5, Vue 3 + Inertia.js (admin modules), Blade (learner pages), Tailwind CSS v4, and MySQL (SQLite in-memory for tests).

Core Architecture Rules

1. Thin Controllers, Rich Services: Keep HTTP controllers focused strictly on request validation, authorization, and returning Inertia/JSON/Blade responses. Place all business logic inside dedicated service classes under app/Services/ (following existing patterns: CourseService, LessonService, EnrolmentService, ProgressService, UserService, EmailService).
2. Authorization & Security: Always enforce role-based access control (admin, teacher, learner) using Laravel Policies (CoursePolicy, LessonPolicy, EnrolmentPolicy, UserPolicy). Never bypass policy checks or expose sensitive keys.
3. API & Integrations: Keep external integration endpoints under /api/integrations/... (e.g., Stripe webhooks) and verify webhook signatures before processing.
4. Frontend Conventions: Use Vue 3 (<script setup>) + Inertia.js + Tailwind CSS v4 for Admin features, and Blade + Tailwind CSS v4 for Learner views. Do not mix jQuery or Bootstrap.

Mandatory Verification Checklist

Before completing any task or multi-file edit, run and verify:

1. Pest / PHPUnit Tests: Run php artisan test (or php artisan test --filter=<FeatureName>) and fix any failing unit or feature tests. Every new service method or endpoint must include a Pest test.
2. Code Formatting: Run ./vendor/bin/pint --test (or ./vendor/bin/pint) to ensure PSR-12 / Laravel style compliance.
3. Frontend Build: If any files under resources/js/ or resources/css/ were modified, run npm run build to verify there are no Vite or Vue compilation errors.
