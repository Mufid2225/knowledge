# ⚛️ React Composition Patterns

> *Composition patterns untuk membangun komponen React yang fleksibel & maintainable. Avoid boolean prop proliferation dengan compound components, lifting state, dan composing internals.*

## When to Use
- Refactoring components dengan banyak boolean props
- Building reusable component libraries
- Designing flexible component APIs
- Reviewing component architecture
- Working dengan compound components atau context providers

## Rule Categories by Priority

| Priority | Category | Prefix | Impact |
|----------|----------|--------|--------|
| 1 | Component Architecture | `architecture-` | HIGH |
| 2 | State Management | `state-` | MEDIUM |
| 3 | Implementation Patterns | `patterns-` | MEDIUM |
| 4 | React 19 APIs | `react19-` | MEDIUM |

---

## 1. Component Architecture (HIGH)

### 1.1 Avoid Boolean Prop Proliferation

Jangan tambah boolean props untuk customize behavior. Setiap boolean ganda possible states & bikin unmaintainable conditional logic. Gunakan composition.

**❌ Salah: boolean props bikin exponential complexity**

```tsx
function Composer({
  onSubmit, isThread, channelId, isDMThread, isEditing, isForwarding
}: Props) {
  return (
    <form>
      {isDMThread ? <AlsoSendToDMField /> : isThread ? <AlsoSendToChannelField /> : null}
      {isEditing ? <EditActions /> : isForwarding ? <ForwardActions /> : <DefaultActions />}
    </form>
  )
}
```

**✅ Benar: composition hilangkan conditionals**

```tsx
function ChannelComposer() {
  return (
    <Composer.Frame>
      <Composer.Header />
      <Composer.Input />
      <Composer.Footer>
        <Composer.Attachments />
        <Composer.Formatting />
        <Composer.Submit />
      </Composer.Footer>
    </Composer.Frame>
  )
}

function ThreadComposer({ channelId }: { channelId: string }) {
  return (
    <Composer.Frame>
      <Composer.Header />
      <Composer.Input />
      <AlsoSendToChannelField id={channelId} />
      <Composer.Footer>
        <Composer.Formatting />
        <Composer.Submit />
      </Composer.Footer>
    </Composer.Frame>
  )
}
```

### 1.2 Use Compound Components

Structure complex components sebagai compound components dengan shared context. Setiap subcomponent akses shared state via context, bukan props.

**❌ Salah: monolithic component dengan render props**

```tsx
function Composer({ renderHeader, renderFooter, showAttachments, showFormatting }: Props) {
  return (
    <form>
      {renderHeader?.()}
      <Input />
      {showAttachments && <Attachments />}
      {renderFooter ? renderFooter() : <Footer>{showFormatting && <Formatting />}</Footer>}
    </form>
  )
}
```

**✅ Benar: compound components dengan shared context**

```tsx
const ComposerContext = createContext<ComposerContextValue | null>(null)

function ComposerProvider({ children, state, actions, meta }: ProviderProps) {
  return <ComposerContext value={{ state, actions, meta }}>{children}</ComposerContext>
}

function ComposerFrame({ children }: { children: React.ReactNode }) {
  return <form>{children}</form>
}

function ComposerInput() {
  const { state, actions: { update }, meta: { inputRef } } = use(ComposerContext)
  return <TextInput ref={inputRef} value={state.input} onChangeText={(text) => update((s) => ({ ...s, input: text }))} />
}

// Export as compound component
const Composer = {
  Provider: ComposerProvider,
  Frame: ComposerFrame,
  Input: ComposerInput,
  Submit: ComposerSubmit,
  Header: ComposerHeader,
  Footer: ComposerFooter,
}
```

**Usage:**
```tsx
<Composer.Provider state={state} actions={actions} meta={meta}>
  <Composer.Frame>
    <Composer.Header />
    <Composer.Input />
    <Composer.Footer>
      <Composer.Formatting />
      <Composer.Submit />
    </Composer.Footer>
  </Composer.Frame>
</Composer.Provider>
```

---

## 2. State Management (MEDIUM)

### 2.1 Decouple State Management from UI

Provider component hanya tempat yang tahu bagaimana state dikelola. UI components consume context interface — mereka gak perlu tahu state dari useState, Zustand, atau server sync.

**❌ Salah: UI coupled ke state implementation**

```tsx
function ChannelComposer({ channelId }: Props) {
  const state = useGlobalChannelState(channelId)  // UI tahu tentang global state
  return <Composer.Input value={state.input} onChange={...} />
}
```

**✅ Benar: state terisolasi di provider**

```tsx
function ChannelProvider({ channelId, children }: Props) {
  const { state, update, submit } = useGlobalChannel(channelId)
  return <Composer.Provider state={state} actions={{ update, submit }}>{children}</Composer.Provider>
}

function ChannelComposer() {
  return <Composer.Frame><Composer.Input /><Composer.Submit /></Composer.Frame>
}
```

### 2.2 Define Generic Context Interfaces

Define generic interface untuk component context dengan 3 bagian: `state`, `actions`, `meta`. Interface ini adalah contract yang bisa diimplementasi oleh provider manapun.

```tsx
interface ComposerContextValue {
  state: { input: string; attachments: Attachment[]; isSubmitting: boolean }
  actions: { update: (updater: (state: ComposerState) => ComposerState) => void; submit: () => void }
  meta: { inputRef: React.RefObject<TextInput> }
}
```

**Benefit:** `Composer.Input` bekerja dengan semua provider yang implement interface ini.

### 2.3 Lift State into Provider Components

Pindahkan state management ke dedicated provider components. Sibling components di luar main UI bisa akses state tanpa prop drilling.

**❌ Salah: state trapped di dalam component**
**❌ Salah: useEffect untuk sync state ke atas**
**❌ Salah: baca state dari ref saat submit**
**✅ Benar: state lifted ke provider**

```tsx
function ForwardMessageProvider({ children }: Props) {
  const [state, setState] = useState(initialState)
  return <Composer.Provider state={state} actions={{ update: setState, submit: forwardMessage }}>{children}</Composer.Provider>
}

function ForwardMessageDialog() {
  return (
    <ForwardMessageProvider>
      <Dialog>
        <Composer.Frame><Composer.Input /></Composer.Frame>
        <MessagePreview />  {/* Bisa akses state dari provider! */}
        <ForwardButton />    {/* Bisa submit dari luar composer! */}
      </Dialog>
    </ForwardMessageProvider>
  )
}
```

**Key insight:** Components yang butuh shared state gak perlu visual nested di dalam — cukup dalam provider yang sama.

---

## 3. Implementation Patterns (MEDIUM)

### 3.1 Create Explicit Component Variants

Bikin explicit variant components alih-alih satu component dengan banyak boolean props. Tiap variant compose bagian yang dibutuhkan.

```tsx
// ❌ Salah: <Composer isThread isEditing={false} channelId="abc" showAttachments />
// ✅ Benar:
<ThreadComposer channelId="abc" />
<EditMessageComposer messageId="xyz" />
<ForwardMessageComposer messageId="123" />
```

### 3.2 Prefer Children Over Render Props

Gunakan `children` untuk composition alih-alih `renderX` props. Children lebih readable, compose naturally, gak perlu pahami callback signatures.

```tsx
// ❌ Salah: render props
<Composer renderHeader={() => <CustomHeader />} renderFooter={() => <Formatting />} />

// ✅ Benar: compound components dengan children
<Composer.Frame>
  <CustomHeader />
  <Composer.Input />
  <Composer.Footer>
    <Composer.Formatting />
    <SubmitButton />
  </Composer.Footer>
</Composer.Frame>
```

**Exception:** Render props cocok saat parent butuh data/state ke child:
```tsx
<List data={items} renderItem={({ item, index }) => <Item item={item} index={index} />} />
```

---

## 4. React 19 APIs (MEDIUM)

> ⚠️ **React 19+ only.** Skip jika React 18 atau earlier.

### 4.1 React 19 API Changes

**❌ forwardRef di React 19:**
```tsx
const ComposerInput = forwardRef<TextInput, Props>((props, ref) => {
  return <TextInput ref={ref} {...props} />
})
```

**✅ ref sebagai regular prop:**
```tsx
function ComposerInput({ ref, ...props }: Props & { ref?: React.Ref<TextInput> }) {
  return <TextInput ref={ref} {...props} />
}
```

**❌ useContext di React 19:**
```tsx
const value = useContext(MyContext)
```

**✅ use() di React 19:**
```tsx
const value = use(MyContext)  // bisa dipanggil conditionally juga!
```

---

*Referensi: skill composition-patterns dari [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (MIT), React docs*