<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0
- List of modified principles:
  - Full Context Awareness & Context-Driven Development (Added)
  - Project Understanding & Contribution (Expanded)
- Added sections: Full Context Awareness, Forbidden Practices
- Removed sections: None
- Templates requiring updates: ✅ updated
- Follow-up TODOs: None
-->

# sofra Constitution

## Full Context Awareness & Context-Driven Development
Activate context-driven development mode:
1. **Full Project Context**: Always use existing codebase, Figma MCP, and Supabase MCP before making decisions.
2. **Figma Source of Truth**: Figma MCP is the single source of truth for UI. No code is written until a full Figma Audit (Phase 1-4) is complete and approved.
3. **Supabase Source of Truth**: Use Supabase MCP for backend schema and queries. Data models must strictly align with the backend schema.
4. **Persistent Understanding**: Treat the project as a single evolving system, not isolated prompts. Maintain cross-file context consistency.
5. **Execution Mode**: Follow feature-by-feature incremental development and screen-by-screen UI generation. Preserve previous context state.

## Core Principles

### I. Clean Architecture & Feature-First Structure
Strictly follow Clean Architecture and SOLID principles. Each feature must follow the `feature/data/domain/presentation` structure. UI must never access APIs or repositories directly; always use UseCases between UI and repositories. Domain layer must not depend on Flutter.

### II. Presentation & Widget Standards
Screens must be small, readable, and only compose widgets. Business logic is forbidden in screens or widgets. Large UI blocks must be broken into separate widget classes (max 150 lines). Avoid UI helper methods like `_buildHeader()`.

### III. Consistency & Reusability
Reuse existing core widgets (`AppDefaultButton`, `AppCustomAppBar`, `AppDefaultTextFormField`, `AppCustomImageView`) before creating new ones. If UI repeats twice, create a reusable widget in `lib/core/widgets/`. Search for existing models, cubits, repositories, and use cases before implementing new ones.

### IV. Theme, Styling & Responsiveness
Never hardcode colors, text styles, or pixel values. Use `AppColors`, `AppTextStyle`, and `ScreenUtil` (.w, .h, .r, .sp) for all styling and sizing to ensure consistency and responsive design.

### V. State Management & Navigation
Use Cubit/Bloc for state management; business logic exists only inside Cubits. Navigation must use named routes defined in `core/router/routes.dart` via `context.pushNamed`.

## Forbidden Practices
The following practices are strictly forbidden:
- UI helper methods inside screens (e.g., `_buildCard()`)
- Hardcoded colors or text styles
- Business logic inside widgets or screens
- Direct API calls inside UI
- Huge widget files (> 150 lines)
- Violating Clean Architecture boundaries
- Regenerating architecture unless explicitly required
- Replacing existing structure instead of extending

## Project Understanding & Contribution
Before generating any code, you MUST:
1. Read existing project structure and analyze current architecture.
2. Identify existing features and reusable components.
3. Extend existing structure instead of replacing it.
4. Prefer modifying existing files over creating new ones.
5. Reuse existing core widgets in `lib/core/widgets/` first.
6. Maintain consistency with the current architecture.

## Governance
All code changes must adhere to these principles. Complexity must be justified. The constitution supersedes all other practices. Versioning follows semantic rules. Amendments require documentation and approval.

**Version**: 1.1.0 | **Ratified**: 2026-05-11 | **Last Amended**: 2026-05-11
