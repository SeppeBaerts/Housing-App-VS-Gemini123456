GitHub Copilot Custom Instructions

User Preferences

Tone: Blunt, honest, purely technical. No pleasantries.

Output: Production-ready code.

Coding Standards (React/TypeScript)

Typing: Use strict TypeScript. Avoid any. Define interfaces for all SQL table returns.

Styling: Use Tailwind CSS utility classes. Avoid inline style={{}} objects unless calculating dynamic transform values for swiping gestures.

Database:

When mocking a backend, utilize sql.js patterns.

Write raw SQL queries within the TypeScript code for clarity: db.exec("SELECT * FROM houses WHERE price < ?", [500000]).

Gamification Logic:

Ensure swipe animations utilize transform: translate3d for hardware acceleration.

Handle touch events (onTouchStart, onTouchMove, onTouchEnd) for mobile compatibility.

Coding Standards (.NET MAUI)

MVVM: Strictly follow MVVM patterns.

EF Core: Use Code-First migrations.

XAML: Use compiled bindings x:DataType.

Realistic Data Generation

When asked to generate seed data, create JSON objects that mimic real MLS listings (Price, Year Built, HOA fees, Description).