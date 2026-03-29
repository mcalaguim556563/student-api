# Copilot instructions for this repository

## Project shape (Laravel 13 minimal app)
- This is a small Laravel 13 API-first student CRUD app on PHP 8.3.
- Core domain path: `routes/api.php` → `App\Http\Controllers\Api\StudentController` → `App\Models\Student` → `students` table migration.
- Student fields are fixed by code + schema: `student_number`, `name`, `course`, `age`, `email`.

## Architecture and data flow to preserve
- Routing uses `Route::apiResource('students', StudentController::class)` in `routes/api.php`.
- Controller methods return JSON directly (`response()->json(...)`) with explicit status codes and message strings.
- Validation is inline in controller methods using `$request->validate([...])` (no Form Request classes currently).
- Persistence uses Eloquent mass assignment with `Student::create($validated)` and `$student->update($validated)`.
- Keep `App\Models\Student::$fillable` aligned with validation + DB schema when adding/removing attributes.

## Important framework wiring detail
- `bootstrap/app.php` currently wires `web`, `commands`, and `health` routes only.
- If API routes are not reachable, register `routes/api.php` in `withRouting(...)` (or run Laravel API install flow) before debugging controllers.

## Existing conventions in this codebase
- Controllers are under `app/Http/Controllers/Api` and use manual not-found checks via `Student::find($id)` + 404 JSON.
- No API Resources/Transformers; responses are raw model objects or `{ message, data }` payloads.
- No service/repository layer yet; keep changes simple unless refactoring is explicitly requested.
- Current tests are starter defaults only (`tests/Feature/ExampleTest.php`, `tests/Unit/ExampleTest.php`).

## Developer workflows (use these first)
- Initial setup: `composer run setup`
- Full local dev stack (server, queue listener, logs, vite): `composer run dev`
- Run tests: `composer test` (uses in-memory sqlite via `phpunit.xml`)
- Frontend only: `npm run dev` / `npm run build`

## Integration/dependency notes
- Runtime deps are intentionally minimal: `laravel/framework` and `laravel/tinker`.
- Dev tooling includes `laravel/pint` (formatting), `phpunit` (tests), `laravel/pail` (log tailing).
- Queue worker is started in `composer dev`; if introducing queued jobs, keep local workflow compatible.

## When implementing changes
- Prefer extending the existing CRUD pattern in `StudentController` for consistency.
- Update all three together for model field changes: migration + validation rules + `$fillable`.
- Add focused Feature tests for API endpoints when behavior changes (status codes + JSON shape).