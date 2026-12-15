# Project Overview

## Purpose

This project is the **NPMD Datafactory core frontend**. It is a React + TypeScript microfrontend that provides fund-market analytics, report creation, report management, user management, and client-environment administration.

The application normally runs inside a separate root application using **Single-SPA**. It can also run independently in development.

## High-Level Architecture

```mermaid
flowchart TD
    A[Root Application] -->|Authentication, theme, client, event bus| B[NPMDCore Microfrontend]
    B --> C[App Providers]
    C --> D[Redux Store]
    C --> E[Apollo GraphQL Client]
    C --> F[Axios REST Client]
    C --> G[React Router]

    G --> H[Overview]
    G --> I[Data Explorer]
    G --> J[My Reports]
    G --> K[Manage Users]
    G --> L[Client Environment]
    G --> M[User Settings]

    H --> N[Highcharts]
    I --> O[Kendo Grid and Filters]
```

## Technology Stack

- React 18
- TypeScript
- Vite
- React Router
- Redux Toolkit
- Apollo Client
- GraphQL Request
- Axios
- Kendo React
- Highcharts
- Single-SPA
- Vitest
- Testing Library
- V8 coverage
- ESLint
- Stylelint
- Sass modules

## Application Startup

### 1. Standalone or Root-App Entry

`src/main.tsx` renders the application for standalone development:

- Checks whether a `root` element exists.
- Calls `renderApp()` with standalone mode enabled.
- Mounts the React application.

`src/NPMDCore.tsx` is the microfrontend entry used by Single-SPA:

- Exports `bootstrap`
- Exports `mount`
- Exports `unmount`

This allows the root application to manage the lifecycle of this MIFE.

### 2. Application Providers

`src/App.tsx` wraps the complete application with:

- Redux `Provider`
- Apollo `Provider`
- Event bus context
- Theme state
- Router
- Global toast host

It receives configuration from the root application:

- Access token
- Logged-in user
- Support email
- Event bus
- Standalone mode

It listens for root-app events such as:

- Theme changes
- Client changes
- Token refreshes
- Logout or authentication updates

### 3. Routing

`src/routes/Router.tsx` defines the application routes:

| Route | Page | Access |
|---|---|---|
| `/spcm-core` | Overview | Available |
| `/spcm-core/data-explorer` | Data Explorer | Available |
| `/spcm-core/my-reports` | My Reports | Available |
| `/spcm-core/manage-users` | Manage Users | Role protected |
| `/spcm-core/client-environment` | Client Environment | Super-admin only |
| `/spcm-core/user-settings` | User Settings | Available |
| Unknown route | 404 page | Available |

Routes are lazy-loaded using `React.lazy()`, reducing the initial JavaScript bundle size.

The router also provides:

- A shared application layout
- Scroll reset on route changes
- Role guards
- 403, 404, and application-error screens
- Suspense loading fallback

## Main Application Areas

### Overview

`src/pages/Overview` is the market and portfolio analytics dashboard.

It contains:

- Fund, deal, asset, and market filters
- Multiple responsive Highcharts visualizations
- Expandable chart cards
- Dynamic chart positioning
- Two-column desktop layout
- Single-column responsive layout
- Chart filtering and layout calculations

Important files:

- `src/pages/Overview/Overview.tsx` — page orchestration
- `src/pages/Overview/hooks/useChartConfigs.tsx` — chart registry
- `src/pages/Overview/hooks/useChartLayout.ts` — filtering and grid placement
- `src/pages/Overview/hooks/useChartHeights.ts` — normal and expanded chart sizing
- `src/pages/Overview/components/OverviewChartGrid.tsx` — chart rendering

The chart system is configuration-oriented. Each chart has:

- A unique key
- A category/filter type
- A badge
- A React render function
- Expand behavior
- Responsive sizing

Individual chart components remain under `src/components/Charts`.

### Data Explorer

`src/pages/DataExplorer` builds custom reports.

The workflow has three steps:

1. Report Type
2. Configuration
3. Data Filters

The configuration currently includes:

- Asset class
- Currency
- Capital base
- Performance metrics
- Report grouping
- Publication date
- Calculation start and end dates
- PME methodologies
- PME benchmark
- Vintage Horizon mode
- Vintage or horizon range

The vintage/horizon feature supports:

- Vintage-based reports
- Horizon-based reports
- Vintage years
- Horizon periods
- Quarterly or annual horizon breakdown
- Reversal and validity validation

`src/pages/DataExplorer/DataExplorer.tsx` currently uses preview data and a Kendo table rather than final report API output. The report configuration API has been integrated, but generated report execution may still be at an implementation or preview stage.

### My Reports

`src/pages/MyReports` manages saved reports.

Features include:

- Report listing
- Search
- Pin/unpin
- Duplicate
- Delete confirmation dialog
- Publication-quarter update indicator
- No-report empty state
- Navigation to Data Explorer
- Role-independent report actions

This page combines table presentation and local state currently. It can be expanded through `src/pages/MyReports/api`.

### Manage Users

`src/pages/ManageUsers` manages users and invitations.

It provides:

- User search
- User editing
- Invitation creation
- Invitation cancellation
- User removal
- Client and environment assignment
- Role restrictions

### Client Environment

`src/pages/ClientEnvironment` is restricted to super administrators.

It manages:

- Client environments
- Environment creation and editing
- Associated users
- Filters and pagination
- Environment deletion confirmation
- User permissions

### User Settings

`src/pages/UserSettings` contains account-level settings and preferences.

## State Management

The global Redux store is configured in `src/store/store.ts`.

| Slice | Responsibility |
|---|---|
| `npmd` | User, access token, selected client, support email |
| `theme` | Light/dark theme |
| `toast` | Global notifications |
| `overviewDropdown` | Overview lookup data and fetch state |
| `dataExplorerConfiguration` | Report configuration snapshot |

The typed hooks in `src/store/hooks.ts` provide `useAppSelector` and `useAppDispatch`.

This avoids repeated raw `useSelector` and `useDispatch` usage and ensures type safety.

## API Communication

### Runtime Configuration

`src/shared/config/configService.ts` loads:

- REST API base URL
- GraphQL base URL

It reads `public/uicore.config.json`, while deployment substitutions are resolved at runtime.

This prevents environment URLs from being rebuilt into the JavaScript bundle.

### REST API

`src/shared/api/rest/axiosClient.ts` provides:

- A shared Axios client
- Runtime base URL
- Bearer authorization
- Content-type headers

`src/shared/api/rest/services/serviceUtil.ts` provides:

- Consistent success/failure result shape
- GET retries for network errors and 5xx responses
- No mutation retries
- Loading, success, failure, and completion callbacks
- Toast notifications

### GraphQL

Two GraphQL approaches exist:

- `graphql-request` for direct operation calls
- Apollo Client for React hooks

The GraphQL client in `src/shared/api/graphql/apolloClient.ts` routes operation names to separate BFF endpoints.

Feature API code belongs under its page:

```text
src/pages/<feature>/api/
  queries/
  mutations/
  service/
  requests.ts
```

This keeps API concerns close to the feature that consumes them.

## Component Organization

### Shared Components

`src/components/common` contains reusable UI components:

- Buttons
- Dropdowns
- Multi-select dropdowns
- Checkboxes
- Radios
- Inputs
- Filters
- Toasts
- Loading spinners
- Chart action controls
- Tooltips
- Footer
- Empty states

These components should be reused instead of recreating basic controls per page.

### Feature Components

Feature-specific components live close to their pages:

```text
src/pages/DataExplorer/components
src/pages/ManageUsers/components
src/pages/Overview/components
src/pages/ClientEnvironment
src/pages/MyReports
```

This follows a feature-based ownership pattern.

### Styling

SCSS modules are used for page and component styling.

Common Kendo design tokens should be used, for example:

- `var(--kendo-spacing-4)`
- `var(--kendo-color-primary)`
- `var(--kendo-color-misc-surface)`
- `var(--kendo-border-radius-md)`

The project also uses Coyote-style or shared application tokens for colors and typography.

## Data Flow Example

A Data Explorer user changes the `Calculation End` value.

![Data Explorer configuration flow](docs/images/data-explorer-flow.svg)

```mermaid
sequenceDiagram
    participant User
    participant Configuration
    participant State
    participant Redux
    participant API
    participant Preview

    User->>Configuration: Change calculation end
    Configuration->>State: Update local state
    Configuration->>Redux: Save configuration snapshot
    State->>API: Generate report request when connected
    API-->>State: Report data and status
    State->>Preview: Build visible report table
```

For current configuration:

1. `Configuration` receives lookup options through `useReportConfigOptions`.
2. The hook requests report configuration from the API.
3. Successful options are cached for the browser session.
4. The component stores selected values in React state.
5. The Redux snapshot slice stores the complete report configuration.
6. `Start Over` clears the Redux snapshot and resets local values.
7. The report preview renders hidden/visible row and column settings.

## Testing and Quality

Tests are co-located with source files:

```text
Component.tsx
Component.spec.tsx
```

The project uses:

- Vitest as the test runner
- Testing Library for DOM interactions
- Vitest coverage for source coverage
- ESLint for TypeScript and React quality
- Stylelint for SCSS
- TypeScript build mode for compiler validation
- SonarQube for PR analysis

Required checks before merging:

```bash
npm run check-types
npm run test:run-coverage
npm run lint
npx lint-staged
```

Development commands:

```bash
npm run dev
npm run dev-qa
npm run dev-RootApp
npm run build-watch
```

## Two-Minute Introduction

> This project is a React and TypeScript microfrontend for the NPMD data platform. It is packaged using Vite and Single-SPA, and normally mounts inside a root application that provides authentication, theme, client selection, and communication events.

> The application has an Overview dashboard for fund, deal, asset, and market analytics. It also includes a Data Explorer for configuring reports, My Reports for managing saved reports, Manage Users for invitations and permissions, and Client Environment for super-admin administration.

> React Router controls navigation, Redux Toolkit manages global application state, and Apollo/Axios communicate with GraphQL and REST BFF services. Kendo React provides the data grid and form controls, while Highcharts renders the overview analytics.

> Runtime API URLs come from a public runtime configuration file instead of build-time environment variables. This allows the same build artifact to be deployed in multiple environments.

> The code is organized by feature, with reusable components under `components/common`, feature-specific components under each page, and API services close to the pages that consume them.

## Ten-Minute Explanation Structure

### 1. Start With Purpose

Explain the product problem:

- Users need to compare private-market data.
- They need predefined portfolio and market graphs.
- They need configurable reports.
- Administrators need client, environment, and user controls.

### 2. Explain Integration

- It is a Single-SPA MIFE.
- The root app provides authentication and shared UI context.
- The MIFE has standalone development support.
- `NPMDCore.tsx` implements the lifecycle contract.

### 3. Explain Application Structure

- `App.tsx` initializes providers.
- `Router.tsx` defines pages and guards.
- `store/` manages shared state.
- `shared/api/` manages communication.
- `pages/` contains major product features.
- `components/` contains reusable UI and charts.
- `hooks/`, `utils/`, `theme/`, and `mock/` support the implementation.

### 4. Explain One Complete Request Flow

Use this example:

> The Overview page dispatches an RTK thunk to fetch dropdown data. The reducer stores loading and success/failure state. The filter bar consumes that state. Chart configurations are filtered and positioned according to the selected category. Each chart receives responsive dimensions and renders using Highcharts.

### 5. Explain One Feature in Depth

The strongest feature for an interview or project walkthrough is **Data Explorer**:

- It has a three-step configuration workflow.
- It fetches lookup options from the report configuration endpoint.
- It maintains local selected values.
- It stores an immutable Redux snapshot.
- It validates calculation-date ordering.
- It supports vintage and horizon methodologies.
- It renders a preview table using Kendo Grid.
- It opens a save dialog and exposes row/column visibility settings.

### 6. Explain Current Implementation Status

Be honest:

- The Data Explorer report preview uses mock rows.
- Its configuration API integration is active.
- Several Overview chart components receive mock or partially integrated data.
- The architecture supports replacing mocks with live services without changing the surrounding page structure.

### 7. Close With Engineering Practices

Mention:

- Lazy-loaded routes
- Runtime configuration
- Typed Redux hooks
- Co-located tests
- Feature-based folders
- Centralized API error handling
- Accessible dialog and control patterns
- Responsive chart layout
- Role-based routing
- PR and CI validation
