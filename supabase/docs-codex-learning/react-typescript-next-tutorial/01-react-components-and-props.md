# React Components And Props

## Lesson Goal

Learn to read React code as JavaScript functions that return UI.

## Concept 1: Components Are Functions With Props

Codebase examples:

- `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`
- `packages/ui-patterns/src/Toc/toc.tsx`
- `apps/studio/pages/project/[ref]/editor/[id].tsx`

`MultipleCodeBlock` receives `files`, optional `value`, and optional `onValueChange`. The component uses those props to decide which tab is active and what code block to render.

Fake teaching example:

```tsx
// fake example
type ProjectCardProps = {
  name: string
  region?: string
  onOpen?: () => void
}

function ProjectCard({ name, region = 'unknown', onOpen }: ProjectCardProps) {
  return (
    <button onClick={onOpen}>
      {name} - {region}
    </button>
  )
}
```

Plain JavaScript translation:

```js
// fake explanation
// ProjectCard is a function.
// It receives one object argument.
// It reads name, region, and onOpen.
// It returns UI.
```

Practice:

1. Open `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`.
2. List each prop.
3. Mark each prop as required or optional.
4. Explain what the component does when `files` is empty.

## Concept 2: Conditional Rendering

Codebase examples:

- `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`: returns `null` when no files exist.
- `packages/ui-patterns/src/Toc/toc.tsx`: `TOCItems` returns `null` for an empty list.
- `apps/studio/pages/_app.tsx`: renders React Query Devtools only outside test environments.

Fake teaching example:

```tsx
// fake example
function EmptyAwareList({ items }: { items: string[] }) {
  if (items.length === 0) return null

  return (
    <ul>
      {items.map((item) => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  )
}
```

Teaching point:

Returning `null` means "render nothing." It is common for optional UI.

Practice:

Write fake `ProjectWarnings({ warnings })` that returns `null` when there are no warnings.

## Concept 3: Rendering Lists With Keys

Codebase examples:

- `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`: maps files to tab triggers and tab contents.
- `packages/ui-patterns/src/Toc/toc.tsx`: maps table-of-contents items to links.

Fake teaching example:

```tsx
// fake example
function ProjectList({ projects }: { projects: Array<{ id: string; name: string }> }) {
  return (
    <div>
      {projects.map((project) => (
        <ProjectCard key={project.id} name={project.name} />
      ))}
    </div>
  )
}
```

Teaching point:

`key` helps React match items between renders. Use stable IDs when possible, not array indexes.

Practice:

1. Find two `.map(...)` calls in `MultipleCodeBlock`.
2. Identify the key.
3. Explain why `file.name` is a stable key for tab files.

## Concept 4: Controlled And Uncontrolled State

Codebase example: `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`

The component can be controlled by a parent through `value`, or it can manage its own internal active value.

Fake teaching example:

```tsx
// fake example
function Toggle({ checked, onCheckedChange }: {
  checked?: boolean
  onCheckedChange?: (value: boolean) => void
}) {
  const isControlled = checked !== undefined
  const [internalChecked, setInternalChecked] = useState(false)
  const active = isControlled ? checked : internalChecked

  function toggle() {
    const next = !active
    if (!isControlled) setInternalChecked(next)
    onCheckedChange?.(next)
  }

  return <button onClick={toggle}>{active ? 'On' : 'Off'}</button>
}
```

Teaching point:

- Controlled: parent owns the value.
- Uncontrolled: component owns the value.
- A component can support both if it is careful.

Practice:

Explain how `MultipleCodeBlock` computes `activeValue`.

## Concept 5: `useEffect` Synchronizes With Outside Change

Codebase examples:

- `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`: resets internal value when files change and the old file no longer exists.
- `apps/studio/pages/project/[ref]/editor/[id].tsx`: creates or activates a tab after selected table data loads.

Fake teaching example:

```tsx
// fake example
useEffect(() => {
  if (!selectedProject) return
  rememberLastProject(selectedProject.id)
}, [selectedProject])
```

Teaching point:

Effects run after render. They are for synchronization: browser APIs, subscriptions, analytics, imperative updates, or state coordination.

Practice:

1. Open `apps/studio/pages/project/[ref]/editor/[id].tsx`.
2. Read the effect that creates or activates a tab.
3. List what values it depends on.
4. Explain why it does not run until `selectedTable` and `projectRef` exist.

## Concept 6: Refs Point To Real DOM Nodes

Codebase examples:

- `packages/ui-patterns/src/Toc/toc.tsx`: `useRef` stores scroll container and TOC container references.
- `packages/ui-patterns/src/Toc/toc-primitive.tsx`: `forwardRef` and merged refs support active-link scrolling.

Fake teaching example:

```tsx
// fake example
function FocusableInput() {
  const inputRef = useRef<HTMLInputElement>(null)

  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </>
  )
}
```

Teaching point:

Use refs when you need to interact with DOM nodes directly. Do not use refs as a substitute for normal state.

