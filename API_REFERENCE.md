## GreenPals API and Component Reference

A concise reference for all public React components, hooks, utilities, services, and Supabase Edge Functions in this repository.

- Project stack: React 19, Vite, TypeScript, Tailwind, shadcn/ui, React Router 7, TanStack Query 5, Supabase JS v2
- Environment: `VITE_SUPABASE_URL`, `VITE_SUPABASE_SERVICE_KEY` must be configured for the app to work

### Table of contents
- Components (UI primitives)
- Components (App)
- Layout and Navigation
- Route Guards
- Hooks
- Utilities and Services
- Supabase Edge Functions (HTTP APIs)

---

## Components (UI primitives)

### Button (`src/components/ui/button.tsx`)
- Named exports: `Button`, `buttonVariants`
- Props: all native `button` props, plus:
  - `variant`: `"default" | "destructive" | "outline" | "secondary" | "ghost" | "link" | "defaultLinear" | "defaultGray" | "higlightedGray"`
  - `size`: `"default" | "sm" | "lg" | "icon"`
  - `asChild?: boolean` (compose with Radix Slot)
- Example:
```tsx
import { Button } from "../components/ui/button";

<Button variant="defaultLinear" size="lg">Proceed</Button>
```

### Card (`src/components/ui/card.tsx`)
- Named exports: `Card`, `CardHeader`, `CardFooter`, `CardTitle`, `CardDescription`, `CardContent`
- Props: native `div` props for each
- Example:
```tsx
import { Card, CardHeader, CardTitle, CardContent, CardFooter } from "../components/ui/card";

<Card>
  <CardHeader><CardTitle>Title</CardTitle></CardHeader>
  <CardContent>Body</CardContent>
  <CardFooter>Footer</CardFooter>
</Card>
```

### Input (`src/components/ui/input.tsx`)
- Named export: `Input`
- Props: native `input` props
- Example:
```tsx
import { Input } from "../components/ui/input";
<Input type="email" placeholder="Email" />
```

### Label (`src/components/ui/label.tsx`)
- Named export: `Label`
- Props: Radix Label root props

### Badge (`src/components/ui/badge.tsx`)
- Named export: `Badge`
- Props:
  - `variant?: "default" | "secondary" | "success" | "danger"`
  - standard `span` HTML attributes
- Example:
```tsx
import { Badge } from "../components/ui/badge";
<Badge variant="success">Active</Badge>
```

### Table (`src/components/ui/table.tsx`)
- Named exports: `Table`, `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell`
- Props: `{ children: React.ReactNode; className?: string }`
- Example:
```tsx
<Table>
  <TableHeader>
    <TableRow>
      <TableHead>Title</TableHead>
      <TableHead>Description</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    <TableRow>
      <TableCell>A</TableCell>
      <TableCell>B</TableCell>
    </TableRow>
  </TableBody>
</Table>
```

### Switch (`src/components/ui/Switch.tsx`)
- Default export: `Switch`
- Props:
  - `checked: boolean`
  - `onCheckedChange: (checked: boolean) => void`
- Example:
```tsx
import Switch from "../components/ui/Switch";
<Switch checked={enabled} onCheckedChange={setEnabled} />
```

### Graph (`src/components/ui/graph.tsx`)
- Default export: `Graph`
- Props: none
- Description: Real-time bar chart of the last 8 hours of energy usage. Subscribes to `public.energy_logs` for the current user and buckets usage hourly.
- Example:
```tsx
import Graph from "../components/ui/graph";
<Card><Graph /></Card>
```

### Search (`src/components/ui/search.tsx`)
- Default export: `Search`
- Props: none

### Logo (`src/components/ui/Logo.tsx`)
- Default export: `Logo`
- Props: none

### Wrapper (`src/components/ui/wrapper.tsx`)
- Default export: `Wrapper`
- Props: `{ children: React.ReactNode }`

### HighlightedButton (`src/components/ui/highlightedButton.tsx`)
- Default export: `HighlightedButton`
- Props:
  - `linkTo: string`
  - `children: ReactElement<IconBaseProps>`
- Behavior: highlights based on current route; wraps a `Button` inside a `NavLink`.

### Toaster (`src/components/ui/sonner.tsx`)
- Named export: `Toaster` (Sonner wrapper)
- Props: Sonner `ToasterProps`

---

## Components (App)

### Devices (`src/components/Devices.tsx`)
- Default export: `Devices`
- Props: none
- Description: Lists user devices (`public.devices`), allows toggling `status` with optimistic updates.
- Example:
```tsx
import Devices from "../components/Devices";
<Devices />
```

### Lights (`src/components/Lights.tsx`)
- Default export: `Lights`
- Props: none
- Description: Local demo of dimmable lights with persisted state.

### Leaderboard (`src/components/Leaderboard.tsx`)
- Default export: `Leaderboard`
- Props: none
- Description: Top users by `eco_pet_level`.

### PetCard (`src/components/PetCard.tsx`)
- Default export: `PetCard`
- Props: none
- Description: Shows current pet level and XP progress; navigates to `/mypal` on click.

### MyPalCard (`src/components/MyPalCard.tsx`)
- Default export: `MyPalCard`
- Props: none
- Description: Detailed pet view, including energy-consumption-based mood.

### ActivityCard (`src/components/ActivityCard.tsx`)
- Default export: `ActivityCard`
- Props:
  - `id: string`
  - `title: string`
  - `description: string`
  - `userId: string`
  - `xp_earned: number`
  - `points_earned: number`
- Description: Renders an activity with a Claim button bound to `useActivityClaim`.
- Example:
```tsx
import ActivityCard from "../components/ActivityCard";

<ActivityCard
  id={activity.id}
  title={activity.activity_type}
  description={activity.activity_description}
  xp_earned={activity.xp_earned}
  points_earned={activity.points_earned}
  userId={userId}
/>
```

### EcoDashboard (`src/components/EcoDashboard.tsx`)
- Default export: `EcoDashboard`
- Props: none
- Description: Static dashboard example using `Table` primitives.

---

## Layout and Navigation

### Layout (`src/components/layout/Layout.tsx` and `src/pages/Layout.tsx`)
- Default export: `Layout`
- Description: Shell with `Sidebar`, `TopBar`, and `Outlet` for nested routes. The component in `components/layout/Layout.tsx` also redirects trailing `/` to `/home`.

### Sidebar (`src/components/layout/sidebar.tsx`)
- Default export: `Sidebar`
- Description: Navigation with highlighted buttons.

### TopBar (`src/components/layout/topbar.tsx`)
- Default export: `Navbar`
- Description: Shows user greeting, points, notifications, and `LogoutButton`.

---

## Route Guards

### ProtectedRoute (`src/components/ProtectedRoute.tsx`)
- Default export: `ProtectedRoute`
- Props: `{ children: React.ReactNode }`
- Behavior: Redirects to `/login` if there is no Supabase session.
- Example:
```tsx
<ProtectedRoute>
  <Layout />
</ProtectedRoute>
```

### UnprotectedRoute (`src/components/UnprotectedRoute.tsx`)
- Default export: `UnprotectedRoute`
- Props: `{ children: React.ReactNode }`
- Behavior: Redirects to `/home` if a session exists.

---

## Hooks

### useLogin (`src/hooks/useLogin.tsx`)
- Named export: `useLogin`
- Returns:
  - `credentials: { email: string; password: string }`
  - `setCredentials: React.Dispatch`
  - `rememberMe: boolean`
  - `setRememberMe: React.Dispatch<boolean>`
  - `handleLogin: (e) => Promise<void>` (persists session in localStorage or sessionStorage)
- Example:
```tsx
const { credentials, setCredentials, rememberMe, setRememberMe, handleLogin } = useLogin();
<form onSubmit={handleLogin}>...</form>
```

### useRegister (`src/hooks/useRegister.tsx`)
- Named export: `useRegister`
- State: `{ formData: { email; password; confirmPassword }, showPassword: boolean }`
- Methods: `setShowPassword`, `handleChange`, `handleSubmit`
- Behavior: validates matching passwords, checks `users.email` uniqueness, calls `supabase.auth.signUp`, navigates to `/home`.

### useUserData (`src/hooks/User.tsx`)
- Named export: `useUserData`
- Query key: `['userData']`
- Returns: TanStack Query result with `{ authUser, publicUser }`
- Errors: throws if not authenticated

### useUserConsumptionStatus (`src/hooks/PetHappiness.tsx`)
- Named export: `useUserConsumptionStatus(userId: string)`
- Query key: `["userConsumptionStatus", userId]`
- RPC: `get_user_consumption_status_for_user({ p_user_id: userId })`
- Data shape:
  - `PetStatus = { user_id: string; user_avg_consumption: number; all_avg_consumption: number; status: 'HAPPY' | 'CONTENT' | 'SAD' }`

### useActivityClaim / useActivities (`src/hooks/ActivityClaim.tsx`)
- Named exports: `useActivityClaim(activityId: string, userId: string)`, `useActivities()`
- Claim behavior: invokes Edge Function `complete_activity`, sets `users.daily_claimed = true`, invalidates `['userData']`
- Activities: fetches active rows from `public.eco_pet_activities`

---

## Utilities and Services

### cn (`src/lib/utils.ts`)
- Named export: `cn(...inputs: ClassValue[]): string`
- Description: Tailwind class merge helper (`clsx` + `tailwind-merge`)

### fetchAllLogs (`src/services/energy-logs.ts`)
- Named export: `fetchAllLogs()`
- Returns: `{ data, error }` where `data` are `public.energy_logs` for the current user
- Example:
```ts
const { data, error } = await fetchAllLogs();
```

### supabase client (`src/utils/supabase.ts`)
- Default export: `supabase`
- Usage:
```ts
import supabase from "../utils/supabase";
const { data, error } = await supabase.from("users").select("*");
```

---

## Supabase Edge Functions (HTTP APIs)
Base URL for HTTP calls: `https://<PROJECT>.supabase.co/functions/v1/<function-name>`
Headers: `Content-Type: application/json`. For authenticated calls as needed, include `Authorization: Bearer <service_role_key or anon key>` depending on function security.

All functions send CORS headers to allow `*` origins (see `corsHeaders`).

### complete_activity (`supabase/functions/complete_activity/index.ts`)
- Method: `POST`
- Request JSON: `{ user_id: string; activity_id: string }`
- Behavior:
  - Validates request
  - Reads `eco_pet_activities` (must be `is_active = true`)
  - Updates `users` XP/level/points
  - Inserts a row into `points`
- Response 200 JSON: `{ message, newXp, newLevel, points_earned }`
- Example (curl):
```bash
curl -X POST \
  "https://<PROJECT>.supabase.co/functions/v1/complete_activity" \
  -H "Content-Type: application/json" \
  -d '{"user_id":"<USER_ID>","activity_id":"<ACTIVITY_ID>"}'
```
- Example (client):
```ts
const { data, error } = await supabase.functions.invoke("complete_activity", {
  body: JSON.stringify({ user_id, activity_id })
});
```

### daily_points (`supabase/functions/daily_points/index.ts`)
- Method: `POST` (or scheduled)
- Behavior: Calculates average energy usage over last 24h, awards points with multiplier (0.75x / 1x / 1.25x), updates `users.total_points`, inserts into `points`.
- Response: `{ message: string }` or `{ error }`
- Example (manual trigger):
```bash
curl -X POST "https://<PROJECT>.supabase.co/functions/v1/daily_points"
```

### deactivate_old_activities (`supabase/functions/deactivate_old_activities/index.ts`)
- Method: `POST` (or scheduled)
- Behavior: Sets `eco_pet_activities.is_active = false` for activities older than 24h.
- Response: `{ message }` or `{ error }`

### restart_dailies (`supabase/functions/restart_dailies/index.ts`)
- Method: `POST` (or scheduled)
- Behavior: Sets `users.daily_claimed = false` for all rows with `daily_claimed = true`.
- Response: `{ message }` or `{ error }`

### energy_usage (`supabase/functions/energy_usage/index.ts`)
- Method: `POST` (or scheduled)
- Behavior: Inserts simulated energy usage rows into `public.energy_logs` for devices with `status = true`.
- Response: `{ message, results }`

### generate-qr (`supabase/functions/generate-qr/index.ts`)
- Method: `POST`
- Request JSON: `{ data: string }`
- Response: `{ qrCode: string }` where `qrCode` is a Data URL
- Example:
```bash
curl -X POST \
  "https://<PROJECT>.supabase.co/functions/v1/generate-qr" \
  -H "Content-Type: application/json" \
  -d '{"data":"hello world"}'
```

---

## Pages (reference only)
- `src/pages/Login.tsx`: demonstrates `useLogin`, `Input`, `Button`
- `src/pages/Register.tsx`: demonstrates `useRegister`
- `src/pages/Home.tsx`: composes `Graph`, `PetCard`, `Devices`, `Lights`
- `src/pages/ActivitiesPage.tsx`: composes `useActivities` + `ActivityCard`
- `src/pages/StatisticsPage.tsx`: wraps `EcoDashboard`

---

## Notes
- All data access is through the shared Supabase client `src/utils/supabase.ts`.
- Query caching keys are defined in each hook; invalidate accordingly when mutating.
- Many app components are self-contained (no props). UI primitives are intended for reuse across the app.