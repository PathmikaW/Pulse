
# PULSE — Expert React Project

## Web & React Native App Breakdown

---

## PROJECT OVERVIEW

 **Goal** : Build Enterprise SaaS Multi-Tenant Dashboard with Web & Mobile Apps
 **Architecture** : Shared business logic, separate UI implementations
 **Focus** : Expert-level patterns, state management, performance optimization

---

## SHARED ARCHITECTURE

### Shared Logic (Used by Both Web & Mobile)

* Redux store setup (Redux Toolkit, normalized state)
* RTK Query API layer (all data fetching)
* Custom hooks (business logic, no UI dependencies)
* TypeScript types and interfaces
* Utils (formatters, validators, helpers)
* Authentication logic (token management, RBAC)
* WebSocket service (real-time updates)

### Platform-Specific Code

* **Web** : React components, Tailwind CSS styling, React Router
* **Mobile** : React Native components, NativeWind styling, React Navigation

---

## PHASE 1: Foundation & Architecture

### Phase 1.1: Project Setup

**Web:**

* Initialize Vite project with React 19 + TypeScript
* Set up Tailwind CSS with design system
* Install Redux Toolkit, RTK Query, React Router

**Mobile:**

* Initialize React Native with Expo (easier development)
* Set up TypeScript support
* Install Redux Toolkit, RTK Query, React Navigation

**Both:**

* Set up shared folder for types, utils, constants
* Configure path aliases across both projects
* Set up ESLint + Prettier for code quality
* Initialize monorepo structure (if using Turbo/Nx)

### Phase 1.2: Folder Structure

```
pulse-monorepo/
├── packages/
│   ├── shared/                 # Shared logic (both projects)
│   │   ├── store/             # Redux setup
│   │   ├── api/               # RTK Query services
│   │   ├── hooks/             # Custom business logic hooks
│   │   ├── types/             # TypeScript definitions
│   │   ├── utils/             # Formatters, validators, helpers
│   │   └── constants/         # App constants, permissions
│   │
│   ├── web/                    # React web app
│   │   ├── src/
│   │   │   ├── features/      # Feature-based modules
│   │   │   ├── shared/        # Web-specific components
│   │   │   ├── pages/         # Page components
│   │   │   └── App.tsx
│   │   └── tailwind.config.ts
│   │
│   └── mobile/                 # React Native app
│       ├── src/
│       │   ├── features/      # Feature-based modules
│       │   ├── shared/        # Mobile-specific components
│       │   ├── screens/       # Screen components
│       │   └── App.tsx
│       └── app.json          # Expo config
│
└── tsconfig.json              # Shared TypeScript config
```

### Phase 1.3: Redux Store & API Setup

**Shared (`packages/shared`):**

* Initialize Redux store with Redux Toolkit
* Create auth slice (state, reducers, selectors)
* Create tasks slice with `createEntityAdapter`
* Create tasksApi with RTK Query
* Create workspace slice for multi-tenant support
* Set up middleware (auth, error handling, logging)

**Web & Mobile:**

* Import store from shared package
* Configure store in App component
* Set up Redux DevTools for debugging

### Phase 1.4: Navigation & Layout

**Web:**

* Set up React Router with main layout
* Create root App component with suspense boundaries
* Build basic header/sidebar layout

**Mobile:**

* Set up React Navigation (Stack Navigator for auth flow)
* Create root navigation structure
* Build tab navigator for main app (Tasks, Workspace, Profile)

 **Deliverable** : Both projects run locally with shared Redux store, basic navigation

---

## PHASE 2: Authentication & RBAC

### Phase 2.1: Shared Auth Logic

**Shared (`packages/shared/hooks`):**

* Create `useAuth()` hook (global auth state)
* Create `usePermissions()` hook (permission checking)
* Create `useTokenRefresh()` hook (token lifecycle)
* Create auth service (login, logout, token refresh)
* Create RBAC utilities (permission validation)

**Shared (`packages/shared/api`):**

* Create authApi with RTK Query
* Implement token refresh with AbortController
* Set up bearer token in request headers
* Handle 401 errors globally

### Phase 2.2: Web Implementation

* Build login page with form validation
* Create `AuthProvider` component (wraps app)
* Build logout button in header
* Implement route protection with `<ProtectedRoute>`
* Create "Access Denied" page
* Add loading skeleton (prevent FOUC)

### Phase 2.3: Mobile Implementation

* Build login screen with form validation
* Create `AuthContext` provider
* Build logout button in profile tab
* Implement auth flow in navigation (Auth Stack → App Stack)
* Add splash screen during initial auth check
* Handle navigation state during token refresh

### Phase 2.4: RBAC Implementation (Both Platforms)

**Shared:**

* Create permission constants (MANAGE_TASKS, VIEW_ANALYTICS, etc.)
* Create RBAC middleware for RTK Query

**Web:**

* Build `<Can>` component for conditional rendering
* Build permission-based route guards
* Show/hide UI elements based on permissions

**Mobile:**

* Build `<Can>` component for conditional rendering (native version)
* Hide tabs/screens user doesn't have access to
* Show "Access Denied" message on forbidden actions

 **Deliverable** : Users log in on both web & mobile, stay logged in, permissions enforced

---

## PHASE 3: Core Task Features & State Management

### Phase 3.1: Shared Task Logic

**Shared (`packages/shared`):**

* Create tasksApi endpoints (getTasks, createTask, updateTask, deleteTask)
* Implement cache invalidation strategy
* Create task-related custom hooks:
  * `useTaskFilters()` (filter state)
  * `useDebouncedSearch()` (debounced search)
  * `useTaskSorting()` (sort state)
  * `useOptimisticUpdate()` (optimistic updates)
  * `useLocalStorage()` (UI state persistence)
* Create task types and validators

### Phase 3.2: Web Implementation

* Build task list page with RTK Query
* Create task card component
* Build task creation modal
* Implement task update with optimistic updates
* Add task deletion with confirmation
* Implement filters, search, sorting UI
* Build infinite scroll with pagination

### Phase 3.3: Mobile Implementation

* Build task list screen (mobile-optimized)
* Create task card component (mobile version)
* Build task creation modal (bottom sheet style)
* Implement swipe-to-delete or long-press delete
* Add filters/search with native keyboard handling
* Build infinite scroll with FlatList
* Optimize for touch interactions

### Phase 3.4: Advanced State Patterns (Shared)

* Implement normalized state with `createEntityAdapter`
* Set up optimistic updates (client update before API response)
* Implement cache invalidation on mutations
* Handle race conditions with AbortController
* Create selectors for efficient data access

 **Deliverable** : Full task CRUD on both web & mobile with same business logic

---

## PHASE 4: Compound Components & Forms

### Phase 4.1: Web Components

**Shared UI Patterns (Web):**

* Build `<Modal>` compound component with Context
* Build `<Select>` dropdown with search
* Build `<TaskFilter>` compound component
* Build `<Form>` compound component
* Build button, input, checkbox, badge components

### Phase 4.2: Mobile Components

**Shared UI Patterns (Mobile):**

* Build bottom sheet modal (instead of center modal)
* Build native picker/selector
* Build native form inputs with validation feedback
* Build action sheet for delete confirmations
* Build pill-style filter buttons

### Phase 4.3: Form Handling (Shared)

**Shared:**

* Integrate `react-hook-form` (works for both web & mobile)
* Integrate `Zod` for schema validation
* Create reusable form hooks

**Web:**

* Use `react-hook-form` with Zod validation
* Build multi-step form for task creation
* Implement field-level debounced validation
* Add form error display with Tailwind

**Mobile:**

* Use `react-hook-form` with Zod validation
* Build step-by-step form flow
* Use native keyboard types (numeric, email, etc.)
* Implement field-level validation with visual feedback

 **Deliverable** : Production-ready forms on both platforms, form validation shared

---

## PHASE 5: Performance Optimization

### Phase 5.1: Web Performance

* Implement route-based code splitting (`React.lazy`)
* Use `Suspense` with skeleton screens
* Implement virtualization with `react-window` (task lists)
* Enable React Compiler (Babel plugin)
* Use strategic `useMemo`/`useCallback`
* Optimize bundle size (<3MB)
* Lazy-load heavy libraries

### Phase 5.2: Mobile Performance

* Use `FlatList` with `removeClippedSubviews` for virtualization
* Implement image lazy loading (cached by React Native)
* Optimize re-renders with `React.memo` for list items
* Use `useCallback` for event handlers
* Split large components with `React.lazy` equivalents
* Reduce bundle size with tree-shaking
* Profile with React Native DevTools

### Phase 5.3: Shared Optimization

* Optimize RTK Query polling (less frequent on mobile)
* Implement efficient selectors with `createSelector`
* Cache API responses strategically
* Implement request deduplication
* Use `keepUnusedDataFor` to control cache lifespan

 **Deliverable** : Fast web app (<3MB), smooth mobile app, efficient state management

---

## PHASE 6: Real-Time Features & WebSocket

### Phase 6.1: Shared WebSocket Service

* Create WebSocket service in Redux middleware
* Implement connection lifecycle management
* Create message queue for offline mode
* Implement exponential backoff retry logic
* Handle network state changes (online/offline)

### Phase 6.2: Web Real-Time Features

* Sync task changes across browser tabs/windows
* Show "User X is editing task Y" presence indicator
* Real-time task list refresh
* Real-time notifications (toast)
* Show activity feed

### Phase 6.3: Mobile Real-Time Features

* Handle network transitions gracefully (WiFi ↔ cellular)
* Implement background message handling (foreground only for MVP)
* Show presence indicators in native UI
* Real-time notifications (native notifications for MVP v2)
* Handle app backgrounding/foregrounding

### Phase 6.4: Conflict Resolution (Shared)

* Detect simultaneous edits (two users editing same task)
* Implement conflict resolution strategy (last-write-wins or UI prompt)
* Handle stale data with server timestamp comparison
* Queue WebSocket updates if offline

 **Deliverable** : Real-time sync on both platforms, presence indicators, offline support

---

## PHASE 7: Testing & Error Handling

### Phase 7.1: Shared Testing Setup

* Set up Vitest for shared logic tests
* Test Redux slices, selectors, reducers
* Test custom hooks with `@testing-library/react-hooks`
* Test utility functions
* Mock RTK Query with MSW

### Phase 7.2: Web Testing

* Unit test React components with `@testing-library/react`
* Integration tests with MSW (Mock Service Worker)
* E2E tests with Playwright
* Test RBAC enforcement
* Test optimistic updates and rollback

### Phase 7.3: Mobile Testing

* Unit test React Native components with `@testing-library/react-native`
* Integration tests with MSW
* E2E tests with Detox or Maestro
* Test navigation flows
* Test native features (permissions, camera, etc.)

### Phase 7.4: Error Handling & Monitoring (Both)

**Shared:**

* Create global error handler for Redux
* Set up error boundary wrapper hook

**Web:**

* Implement error boundaries (catch React errors)
* Integrate Sentry for error tracking
* Log errors with user context

**Mobile:**

* Implement error boundaries for React Native
* Integrate Sentry for error tracking
* Handle native crashes gracefully
* Log errors with device info

 **Deliverable** : Comprehensive tests, error tracking on both platforms

---

## PHASE 8: Deployment & Production Polish

### Phase 8.1: Web Deployment

* Set up GitHub Actions CI/CD pipeline
* Auto-run linting, tests, build on every push
* Deploy to Vercel/Netlify (staging on dev, production on main)
* Set up Lighthouse CI for performance monitoring
* Implement blue-green deployment strategy

### Phase 8.2: Mobile Deployment

* Set up GitHub Actions for mobile builds
* Build iOS and Android with EAS (Expo Application Services)
* Set up TestFlight (iOS) and Google Play Console (Android)
* Implement over-the-air updates with EAS Updates
* Automate app store deployments

### Phase 8.3: Environment Management (Both)

* Configure `.env.local`, `.env.staging`, `.env.production`
* API URL switching per environment
* Feature flags for staged rollouts
* Build version tracking

### Phase 8.4: Monitoring & Observability (Both)

* Set up Sentry for crash reporting
* Monitor Web Vitals on web app
* Monitor app startup time on mobile
* Track custom metrics (task load time, sync latency)
* Set up performance dashboards
* Monitor API response times and error rates

### Phase 8.5: Documentation & Release

* Document API contracts and schemas
* Create deployment runbooks for web and mobile
* Document architecture decisions (ADRs)
* Create onboarding guides
* Set up release notes automation

 **Deliverable** : Both apps deployed to production, CI/CD automated, monitoring active

---

## EXPERT-LEVEL CONCEPTS BY PLATFORM

### Web-Specific

* Route-based code splitting with `React.lazy`
* Virtual scrolling with `react-window`
* Advanced form handling with `react-hook-form`
* Responsive design with Tailwind
* Browser DevTools profiling

### Mobile-Specific

* Native navigation with React Navigation
* FlatList virtualization for large lists
* Native keyboard handling
* App lifecycle management (foreground/background)
* Native module integration (if needed)

### Shared (Both Platforms)

* Normalized Redux state with `createEntityAdapter`
* RTK Query cache invalidation
* Optimistic updates with rollback
* Race condition prevention (AbortController)
* WebSocket lifecycle management
* RBAC enforcement at multiple layers
* Custom hooks for business logic
* TypeScript strict mode usage

---

## SUCCESS METRICS BY PHASE

| Phase | Web Metrics                                  | Mobile Metrics                          |
| ----- | -------------------------------------------- | --------------------------------------- |
| 1     | Setup complete, folder structure ready       | Setup complete, folder structure ready  |
| 2     | Auth works, RBAC enforced, no FOUC           | Auth works, navigation handling correct |
| 3     | Task CRUD smooth, optimistic updates instant | Task CRUD smooth, FlatList performant   |
| 4     | Forms validate, components reusable          | Forms validate, native UX feel          |
| 5     | Bundle <3MB, 60fps scrolling                 | App startup <2s, smooth FlatList        |
| 6     | Real-time sync <100ms, activity feed         | Real-time sync, offline queueing        |
| 7     | 80%+ test coverage, Sentry tracking          | 80%+ test coverage, crash tracking      |
| 8     | Lighthouse >90, zero-downtime deploy         | App Store live, OTA updates working     |

---

## TOOLS & TECHNOLOGIES BY PLATFORM

| Phase | Web                          | Mobile                   | Shared                |
| ----- | ---------------------------- | ------------------------ | --------------------- |
| 1     | Vite, Tailwind, React Router | Expo, React Navigation   | TS, Redux Toolkit     |
| 2     | React Router guards          | Navigation auth flow     | RTK Query, auth hooks |
| 3     | Form validation              | Native forms             | RTK Query, hooks      |
| 4     | react-hook-form, Zod         | react-hook-form, Zod     | Custom hooks          |
| 5     | React.lazy, react-window     | FlatList, code splitting | createSelector        |
| 6     | WebSocket, activity feed     | WebSocket, offline queue | Redux middleware      |
| 7     | Vitest, Playwright           | Detox, Maestro           | MSW, Vitest           |
| 8     | Vercel, GitHub Actions       | EAS Build, TestFlight    | Sentry, monitoring    |

---

## DEVELOPMENT STRATEGY

### Option 1: Sequential (Web First, Then Mobile)

1. Build Phase 1-8 for web completely
2. Then build Phase 1-8 for mobile
3. **Advantage** : Focus on one platform at a time
4. **Disadvantage** : Slower to get mobile app to production

### Option 2: Parallel (Web & Mobile Together)

1. Do Phase 1 for both simultaneously
2. Do Phase 2 for both simultaneously
3. Continue alternating phases
4. **Advantage** : Share learnings, keep both in sync
5. **Disadvantage** : More context switching

### Option 3: Minimum Viable (MVP Focus)

1. Build Phase 1-3 for both (auth + task CRUD)
2. Deploy Phase 1-3 to production on both platforms
3. Then continue with Phase 4-8 as post-MVP improvements
4. **Advantage** : Get real user feedback faster
5. **Disadvantage** : Technical debt from rushed phases

 **Recommended** : Option 2 (Parallel) — Keep both platforms in sync, share best practices

---

## SHARED CODE REUSABILITY

### High Reusability (70-90%)

* Redux store and slices
* RTK Query API services
* Custom hooks (business logic)
* TypeScript types and interfaces
* Utility functions
* Constants and permissions
* Validators (Zod schemas)
* WebSocket service

### Medium Reusability (30-50%)

* Form handling logic (`react-hook-form` setup)
* Error handling patterns
* Testing utilities
* Mock data factories

### Low Reusability (0-20%)

* UI components (different styling approaches)
* Navigation structure (different patterns)
* Styling (Tailwind vs NativeWind)
* Platform-specific features

---

## MONOREPO SETUP RECOMMENDATION

Use **Turborepo** or **Nx** for monorepo management:

```
pulse/
├── packages/
│   ├── shared/        # Shared business logic
│   ├── web/           # React web app
│   └── mobile/        # React Native app
├── turbo.json
├── tsconfig.json
└── package.json
```

**Benefits:**

* Single source of truth for shared code
* Unified testing and linting
* Automatic dependency management
* Faster CI/CD with caching

---

## NEXT STEPS

1. **Decide development strategy** (sequential, parallel, or MVP-first)
2. **Set up monorepo** with Turborepo/Nx
3. **Start Phase 1** for both platforms
4. **Keep both in sync** during development
5. **Share learnings** between web and mobile teams
