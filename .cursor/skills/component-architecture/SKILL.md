---
name: component-architecture
description: Enforces React component architecture with 150-line limit, container/presentational pattern, and proper structure. Use when creating or modifying React components (.tsx, .jsx files). MANDATORY validation before finalizing any component. Triggers plan-first workflow when splitting components is needed.
---

# React Component Architecture

**MANDATORY ENFORCEMENT:** This skill actively validates and enforces component architecture rules. Before finalizing ANY React component, you MUST check line count and structure.

## File Length Limit

**CRITICAL RULE:** Never create or finalize a component file longer than **150 lines**.

If a component exceeds 150 lines, you MUST:
1. **STOP** before finalizing
2. **Use plan-first skill** to show implementation plan for splitting
3. **Wait for user approval** before proceeding
4. Split into:
   - Container component (data fetching, state management)
   - Presentational component (UI rendering)
   - Custom hook (complex stateful logic)

## Domain-Based Folder Structure (MANDATORY)

**CRITICAL RULE:** Components MUST be organized into domain-specific folders.

### Folder Organization Rules

1. **Domain folders**: Group related components by business domain
   - `/components/orders/` - All order-related components
   - `/components/inventory/` - All inventory-related components
   - `/components/products/` - All product-related components
   - `/components/stores/` - All store-related components

2. **UI components**: Generic reusable components go in `/components/ui/`
   - Button, Input, Modal, etc. (domain-agnostic)

3. **Feature components**: Domain-specific components go in domain folders
   - OrderCreationForm → `/components/orders/OrderCreationForm.tsx`
   - InventoryTable → `/components/inventory/InventoryTable.tsx`
   - ProductCard → `/components/products/ProductCard.tsx`

### Examples

✅ **Correct organization:**
```
/components/
  /orders/
    OrderCreationForm.tsx
    OrderList.tsx
    OrderItemRow.tsx
  /inventory/
    InventoryTable.tsx
    InventoryTransferForm.tsx
  /ui/
    Button.tsx
    Input.tsx
```

❌ **Wrong - all components in root:**
```
/components/
  OrderCreationForm.tsx
  InventoryTable.tsx
  OrderList.tsx
  Button.tsx
```

### When Creating Components

Before creating a component, determine:
1. **Is it domain-specific?** → Place in domain folder (`/orders/`, `/inventory/`, etc.)
2. **Is it generic/reusable?** → Place in `/ui/`
3. **Does the domain folder exist?** → Create it if needed

## Validation Workflow

Before finalizing ANY component, follow this MANDATORY checklist:

```
Component Validation Checklist:
- [ ] Checked line count (must be ≤ 150 lines)
- [ ] If > 150 lines: Created plan-first plan for splitting
- [ ] Correct component structure (container/presentational if needed)
- [ ] Extracted hooks for complex logic (if applicable)
- [ ] Correct location (domain folder: /orders/, /inventory/, etc. OR /ui/ for generic)
- [ ] Domain folder created if needed (not in root /components/)
- [ ] Named exports used (not default, except pages/layouts)
- [ ] 'use client' only when necessary
- [ ] Types in separate file if >3 types
```

**If component exceeds 150 lines:**
1. **DO NOT finalize the component**
2. **Immediately use plan-first skill** to create and show implementation plan
3. Plan must show:
   - Which files will be created (container, presentational, hook, types)
   - How logic will be split
   - What goes in each file
   - Estimated line counts for each file
4. **Wait for user approval** before creating split files

## Component Structure

### Simple Components (under 80 lines)

**Generic reusable components** → Single file in `/components/ui/`:

```typescript
// /components/ui/Button.tsx
interface ButtonProps {
  children: React.ReactNode
  variant?: 'primary' | 'secondary'
  onClick?: () => void
}

export function Button({ children, variant = 'primary', onClick }: ButtonProps) {
  return <button className={styles[variant]} onClick={onClick}>{children}</button>
}
```

**Domain-specific components** → Single file in domain folder:

```typescript
// /components/orders/OrderStatusBadge.tsx
interface OrderStatusBadgeProps {
  status: 'pending' | 'completed' | 'cancelled'
}

export function OrderStatusBadge({ status }: OrderStatusBadgeProps) {
  return <span className={styles[status]}>{status}</span>
}
```

### Feature Components (80-150 lines)

**Domain-specific feature components** → Domain folder with structure:

```
/components/orders/
  OrderCreationFormContainer.tsx  ← container (data + logic)
  OrderCreationForm.tsx            ← presentational (UI only)
  useOrderItems.ts                 ← custom hook
  useOrderSubmission.ts            ← custom hook
  OrderItemRow.tsx                 ← sub-component
  CustomerInfoForm.tsx             ← sub-component
  types.ts                         ← local types (if >3 types)
```

**Note:** For complex features, components can be in the same domain folder without sub-folders, as long as they're organized and all under 150 lines.

## Container vs Presentational

### Container Component (`index.tsx`)

Responsibilities:
- Data fetching (Server Component) - **Use parallel fetching pattern** (see Integration section)
- State management (Client Component)
- Business logic
- Passing props to presentational

**CRITICAL: Parallel Data Fetching**

When fetching multiple data sources, use component composition to parallelize fetches. React Server Components execute sequentially within a tree, so structure containers to fetch in parallel.

**Incorrect (sequential waterfall):**
```typescript
// /components/features/UserProfile/index.tsx
import { UserProfile } from './UserProfile'

export default async function UserProfileContainer({ userId }: { userId: string }) {
  const user = await fetchUser(userId)  // Waits for this
  const posts = await fetchUserPosts(userId)  // Then waits for this
  return <UserProfile user={user} posts={posts} />
}
```

**Correct (parallel fetching):**
```typescript
// /components/features/UserProfile/index.tsx
import { UserProfile } from './UserProfile'

async function UserData({ userId }: { userId: string }) {
  const user = await fetchUser(userId)
  return <UserProfile user={user} />
}

async function UserPosts({ userId }: { userId: string }) {
  const posts = await fetchUserPosts(userId)
  return <UserPostsList posts={posts} />
}

export default function UserProfileContainer({ userId }: { userId: string }) {
  return (
    <>
      <UserData userId={userId} />
      <UserPosts userId={userId} />
    </>
  )
}
```

**Alternative with Promise.all (when data must be combined):**
```typescript
// /components/features/UserProfile/index.tsx
import { UserProfile } from './UserProfile'

export default async function UserProfileContainer({ userId }: { userId: string }) {
  // Fetch in parallel, then combine
  const [user, posts] = await Promise.all([
    fetchUser(userId),
    fetchUserPosts(userId)
  ])
  return <UserProfile user={user} posts={posts} />
}
```

**Reference:** See `vercel-react-best-practices` skill for detailed parallel fetching patterns (`server-parallel-fetching` rule).

### Presentational Component (`FeatureName.tsx`)

Responsibilities:
- UI rendering only
- Receive props from container
- No data fetching
- No business logic

```typescript
// /components/features/UserProfile/UserProfile.tsx
'use client'

import type { User } from './types'

interface UserProfileProps {
  user: User
}

export function UserProfile({ user }: UserProfileProps) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  )
}
```

## Custom Hooks

Extract complex stateful logic to `/hooks/useXxx.ts` or `useFeatureName.ts`:

```typescript
// /components/features/UserProfile/useUserProfile.ts
export function useUserProfile(userId: string) {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetchUser(userId).then(setUser).finally(() => setLoading(false))
  }, [userId])

  return { user, loading }
}
```

## When to Use 'use client'

Add `'use client'` ONLY when component uses:
- `useState`, `useEffect`, `useRef`
- Event handlers (`onClick`, `onChange`, `onSubmit`)
- Browser APIs (`window`, `document`, `localStorage`)

**Default**: Every component is a Server Component

## Type Definitions

### Small Components (1-3 types)
Define inline or at top of file

### Feature Components (>3 types)
Create `types.ts` in the feature directory

```typescript
// /components/features/UserProfile/types.ts
export interface User {
  id: string
  name: string
  email: string
  avatar?: string
}

export interface UserProfileProps {
  user: User
  onEdit?: (user: User) => void
}
```

## Export Pattern

Prefer **named exports** over default exports:

```typescript
// ✅ Good
export function UserProfile() { }

// ❌ Avoid (except pages and layouts)
export default function UserProfile() { }
```

## Example: Complete Feature Structure

```
/components/features/TodoList/
  index.tsx
  TodoList.tsx
  useTodoList.ts
  types.ts
```

**index.tsx** (Container):
```typescript
import { TodoList } from './TodoList'
import { getTodos } from '@/lib/todos'
import { getCategories } from '@/lib/categories'

// Example with parallel fetching
export default async function TodoListContainer() {
  // Fetch multiple data sources in parallel
  const [todos, categories] = await Promise.all([
    getTodos(),
    getCategories()
  ])
  return <TodoList todos={todos} categories={categories} />
}
```

**TodoList.tsx** (Presentational):
```typescript
'use client'

import type { Todo } from './types'

interface TodoListProps {
  todos: Todo[]
}

export function TodoList({ todos }: TodoListProps) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  )
}
```

**useTodoList.ts** (Hook):
```typescript
export function useTodoList(initialTodos: Todo[]) {
  const [todos, setTodos] = useState(initialTodos)
  
  const addTodo = (title: string) => {
    const newTodo = { id: crypto.randomUUID(), title, completed: false }
    setTodos([...todos, newTodo])
  }
  
  return { todos, addTodo }
}
```

**types.ts** (Types):
```typescript
export interface Todo {
  id: string
  title: string
  completed: boolean
}
```

## Integration with plan-first Skill

When a component exceeds 150 lines or needs splitting:

1. **STOP** before finalizing
2. **Trigger plan-first skill** automatically
3. Show implementation plan with:
   - **Files to create:** List all files (container, presentational, hook, types)
   - **Line estimates:** Estimated lines for each file
   - **Logic distribution:** What goes in each file
   - **Dependencies:** Which files depend on which
4. **Wait for user approval** before creating files
5. Only proceed after approval

Example plan format when splitting:

```markdown
## 🎯 Implementation Plan: Split ComponentName

**Reason:** Component exceeds 150 lines (currently 245 lines)
**Files to create:** 3
**Estimated complexity:** Medium

### Overview
Split ComponentName into container/presentational pattern with custom hook for state management.

### Implementation Steps

#### Step 1: Create Container Component
**File:** `components/features/ComponentName/index.tsx`
**Action:** Create
**Estimated lines:** ~40

**What:**
- Data fetching logic
- State management setup
- Pass props to presentational component

#### Step 2: Create Presentational Component
**File:** `components/features/ComponentName/ComponentName.tsx`
**Action:** Create
**Estimated lines:** ~80

**What:**
- UI rendering only
- Receive props from container
- No business logic

#### Step 3: Create Custom Hook
**File:** `components/features/ComponentName/useComponentName.ts`
**Action:** Create
**Estimated lines:** ~50

**What:**
- Complex stateful logic
- Event handlers
- State management functions

**Proceed with this plan?** (yes/no/modify)
```

## Workflow Summary

1. **Creating/Modifying Component:**
   - Determine domain (orders, inventory, products, etc.) or if generic (/ui/)
   - Create domain folder if needed (e.g., `/components/orders/`)
   - Check line count as you write
   - If approaching 150 lines, prepare to split

2. **If Component Exceeds 150 Lines:**
   - STOP immediately
   - Use plan-first skill to show split plan
   - Wait for approval
   - Then create split files in the same domain folder

3. **Before Finalizing:**
   - Run validation checklist
   - Verify line count ≤ 150
   - Verify component is in correct domain folder (not root `/components/`)
   - Verify structure follows patterns
   - Verify exports and 'use client' usage

4. **After Approval:**
   - Create files according to plan in correct domain folder
   - Verify each file is ≤ 150 lines
   - Ensure proper structure
   - Ensure domain folder organization

## Integration with Other Skills

This skill works together with:

1. **vercel-react-best-practices** - Performance optimization
   - Use `server-parallel-fetching` rule for parallel data fetching in containers
   - Follow `server-serialization` rule to minimize data passed to client components
   - Apply `bundle-*` rules for bundle optimization
   - **Note:** React 19 Compiler handles memoization automatically - do NOT use React.memo(), useMemo(), or useCallback()

2. **next-best-practices** - Next.js conventions
   - Follow RSC boundaries (Server Components by default)
   - Use proper data patterns (Server Components vs Route Handlers vs Server Actions)
   - Apply async patterns for Next.js 16+ (async params, searchParams)

3. **plan-first** - Planning workflow
   - Automatically triggers when component exceeds 150 lines
   - Shows implementation plan before splitting components

**Workflow Integration:**
- When creating containers: Apply parallel fetching patterns from `vercel-react-best-practices`
- When splitting components: Use `plan-first` to show split plan
- When optimizing: Reference `vercel-react-best-practices` for performance patterns
- When using Next.js features: Reference `next-best-practices` for conventions

## Key Principles

- **150 lines is a hard limit** - not a suggestion
- **Domain folder organization** - components must be in domain folders (/orders/, /inventory/, etc.) or /ui/ for generic
- **Always check before finalizing** - validation is mandatory
- **Plan-first when splitting** - user must approve split approach
- **Container/presentational pattern** - for feature components
- **Parallel data fetching** - use component composition or Promise.all
- **Extract hooks** - for complex stateful logic
- **Named exports** - except pages/layouts
- **Server Components by default** - 'use client' only when needed
- **No manual memoization** - React 19 Compiler handles it automatically
