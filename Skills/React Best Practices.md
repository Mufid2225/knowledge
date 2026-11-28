# ⚡ React Best Practices

> *Panduan performance optimization untuk React & Next.js dari Vercel Engineering. 70+ rules across 8 categories, prioritized by impact.*

## When to Use
- Writing new React components atau Next.js pages
- Implementing data fetching (client atau server-side)
- Reviewing code untuk performance issues
- Refactoring existing React/Next.js code
- Optimizing bundle size atau load times

## Rule Categories by Priority

| Priority | Category | Prefix | Impact |
|----------|----------|--------|--------|
| 1 | Eliminating Waterfalls | `async-` | CRITICAL |
| 2 | Bundle Size Optimization | `bundle-` | CRITICAL |
| 3 | Server-Side Performance | `server-` | HIGH |
| 4 | Client-Side Data Fetching | `client-` | MEDIUM-HIGH |
| 5 | Re-render Optimization | `rerender-` | MEDIUM |
| 6 | Rendering Performance | `rendering-` | MEDIUM |
| 7 | JavaScript Performance | `js-` | LOW-MEDIUM |
| 8 | Advanced Patterns | `advanced-` | LOW |

---

## 1. Eliminating Waterfalls (CRITICAL)

Waterfall adalah #1 performance killer. Setiap sequential await tambah full network latency.

### 1.1 Check Cheap Conditions Before Async Flags

**❌ Salah:**
```typescript
const someFlag = await getFlag()
if (someFlag && someCondition) { /* ... */ }
```

**✅ Benar: cek sync condition dulu**
```typescript
if (someCondition) {
  const someFlag = await getFlag()
  if (someFlag) { /* ... */ }
}
```

### 1.2 Defer Await Until Needed

**❌ Salah: block kedua branch**
```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  const userData = await fetchUserData(userId)
  if (skipProcessing) return { skipped: true }  // tapi udah tunggu userData
  return processUserData(userData)
}
```

**✅ Benar: hanya block saat butuh**
```typescript
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) return { skipped: true }  // langsung return, gak fetch
  const userData = await fetchUserData(userId)
  return processUserData(userData)
}
```

### 1.3 Promise.all() for Independent Operations

**❌ Salah: sequential, 3 round trips**
```typescript
const user = await fetchUser()
const posts = await fetchPosts()
const comments = await fetchComments()
```

**✅ Benar: parallel, 1 round trip**
```typescript
const [user, posts, comments] = await Promise.all([
  fetchUser(), fetchPosts(), fetchComments()
])
```

### 1.4 Strategic Suspense Boundaries

**❌ Salah: wrapper blocked by data**
```tsx
async function Page() {
  const data = await fetchData()  // Block entire page
  return <div><Sidebar /><DataDisplay data={data} /></div>
}
```

**✅ Benar: wrapper show immediately, data stream in**
```tsx
function Page() {
  return (
    <div>
      <Sidebar />
      <Suspense fallback={<Skeleton />}>
        <DataDisplay />
      </Suspense>
    </div>
  )
}
```

---

## 2. Bundle Size Optimization (CRITICAL)

### 2.1 Avoid Barrel File Imports

Import langsung dari source files untuk avoid load ribuan unused modules. Popular icon libraries bisa punya **10,000+ re-exports** — import butuh **200-800ms**.

**❌ Salah:**
```tsx
import { Check, X, Menu } from 'lucide-react'  // Loads 1,583 modules
```

**✅ Benar (Next.js 13.5+):**
```tsx
// Next.js auto-transforms ke direct imports
import { Check, X, Menu } from 'lucide-react'  // Works & optimized!
```

**✅ Benar (non-Next.js):**
```tsx
import Button from '@mui/material/Button'
```

### 2.4 Dynamic Imports for Heavy Components

**❌ Salah: Monaco bundles with main chunk (~300KB)**
```tsx
import { MonacoEditor } from './monaco-editor'
```

**✅ Benar: Monaco loads on demand**
```tsx
import dynamic from 'next/dynamic'
const MonacoEditor = dynamic(() => import('./monaco-editor').then(m => m.MonacoEditor), { ssr: false })
```

---

## 3. Server-Side Performance (HIGH)

### 3.1 Authenticate Server Actions Like API Routes

Server Actions adalah public endpoints — **always** verify auth **di dalam** action.

```typescript
'use server'
export async function deleteUser(userId: string) {
  const session = await verifySession()
  if (!session) throw unauthorized('Must be logged in')
  if (session.user.role !== 'admin') throw unauthorized('Forbidden')
  await db.user.delete({ where: { id: userId } })
}
```

### 3.7 Parallel Data Fetching with Component Composition

**❌ Salah:** Sidebar nunggu Page fetch selesai
**✅ Benar:** Fetch parallel dengan composition

```tsx
async function Header() { const data = await fetchHeader(); return <div>{data}</div> }
async function Sidebar() { const items = await fetchSidebarItems(); return <nav>...</nav> }
export default function Page() { return <div><Header /><Sidebar /></div> }
```

---

## 4. Re-render Optimization (MEDIUM)

### 5.1 Derive State During Rendering

**❌ Salah:**
```tsx
const [fullName, setFullName] = useState('')
useEffect(() => { setFullName(firstName + ' ' + lastName) }, [firstName, lastName])
```

**✅ Benar: derive during render**
```tsx
const fullName = firstName + ' ' + lastName
```

### 5.4 Don't Define Components Inside Components

```tsx
// ❌ Salah: remounts on every render!
function UserProfile({ user, theme }) {
  const Avatar = () => <img src={user.avatarUrl} className={theme === 'dark' ? 'dark' : 'light'} />
  return <Avatar />
}

// ✅ Benar: pass props
function Avatar({ src, theme }: { src: string; theme: string }) { ... }
function UserProfile({ user, theme }) { return <Avatar src={user.avatarUrl} theme={theme} /> }
```

### 5.13 Use Transitions for Non-Urgent Updates

```tsx
const [isPending, startTransition] = useTransition()
function handleClick() {
  startTransition(() => { setFilter(input) })  // Non-urgent, keeps input responsive
}
```

---

## 5. JavaScript Performance (LOW-MEDIUM)

### 7.2 Build Index Maps for Repeated Lookups

```typescript
// ❌ forEach cari O(n) setiap lookup
items.forEach(item => { const match = allUsers.find(u => u.id === item.userId) })

// ✅ Build Map untuk O(1) lookup
const userMap = new Map(allUsers.map(u => [u.id, u]))
items.forEach(item => { const match = userMap.get(item.userId) })
```

### 7.13 Use Set/Map for O(1) Lookups

```typescript
// ❌ Array.includes: O(n)
if (allowedIds.includes(id)) { ... }

// ✅ Set.has: O(1)
const allowedSet = new Set(allowedIds)
if (allowedSet.has(id)) { ... }
```

---

## 6. Advanced Patterns (LOW)

### 8.3 Store Event Handlers in Refs

```tsx
// Store callback terbaru tanpa re-render
const onClickRef = useRef(onClick)
onClickRef.current = onClick
useEffect(() => {
  const handler = () => onClickRef.current()
  element.addEventListener('click', handler)
  return () => element.removeEventListener('click', handler)
}, [])
```

---

*Referensi: skill react-best-practices dari [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (MIT), React docs*