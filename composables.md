# Composables

## Naming convention

React hooks use `useXXX` as their naming convention. The same has been used in Vue RFCs when showing examples of logic extraction and code reuse. The reasons for this are to:
- signal that it is a hook and as such that React's 'rules of hooks' apply
- make naming consistent between internal hooks (useState, useEffect, etc) and custom ones

Neither 1 or 2 are really applicable to Vue, since there are no internal `useXXX` 'hooks' in the same way, and the limitations in React that necessitated the 'rules of hooks' do not exist.

All this to say that while having a consistent naming convention is probably a good idea, the specific one of `useXXX` is not necessarily a strict rule at this point (other than having been used in RFC examples and it might become the de facto official convention for Vue as well).

## Parameters

The list of function parameters should follow strict rules. If props and/or context are used in the function, they should be the first parameters, with props coming before context.

```jsx
// CORRECT
useXXX()
useXXX(props)
useXXX(context)
useXXX(props, context)
useXXX(foo)
useXXX(props, context, foo)

// INCORRECT
useXXX(foo, props)
useXXX(props, foo, context)
useXXX(context, props)
```

### Discussion

Is it worth it to always pass props and context as first two arguments regardless of if they are used or not, to further standardize this?

## Props

We need to find a good way of specifying the props associated with a composition function, and their type definitions. This also includes changing the default value of a prop.

### Possible implementation

```tsx
// Composition Function
interface FooProps {
  foo: number
  bar?: string[]
}

export const FooProps = (defaults: Partial<FooProps> = { foo: 1 }) => ({
  foo: {
    type: Number,
    default: defaults.foo,
  },
  bar: {
    type: Array,
    default: () => defaults.bar,
  },
})

export function useFoo (props: FooProps) {
  return { ... }
}
```

```tsx
// Usage
export default createComponent({
	props: {
		...FooProps({
			foo: 10
		}),
  },
  setup (props, context) {
		useFoo(props)
	}
})
```

## Ref or Reactive

My initial assumption is that we most likely want to restrict our usage to only refs. It will make it easier to reason about code and to know if a given variable is reactive or not.

```jsx
// Composition function
export default useFoo() {
	const bar = ref(0)
	
	bar.value += 1
	
	return {
		bar
	}
}

// usage
const { bar } = useFoo()

bar.value += 1
```

There is the possibility of using `reactive` together with `toRefs` to at least make the public API use only refs, but I would still recommend we stick to refs all the time for consistency.

```jsx
// Composition Function
export default useFoo() {
	const foo = reactive({
		bar: 0
	})
	
	foo.bar += 1
	
	return toRefs(foo)
}

// Usage
const { bar } = useFoo()

bar.value += 1
```

## Return value

Composition functions should always return an object. That way we can destructure multiple return values. Reactive values on the object should be refs.

```jsx
// CORRECT
return {
	foo: 1,
  bar: ref('hello')
}

// INCORRECT
return ref('hello')
return reactive({ ... })
return {
	foo: reactive({ ... })
}
```

If you are returning data that is supposed to be applied to a vnode (class, style, listener bindings etc), return all of that in a single computed object. That way we can make use of the `mergeProps` helper to easily combine it with other data.

```tsx
function useFoo (props) {
	const foo = computed(() => {
		return {
			class: {},
      style: {},
			onClick: () => {},
		}
	})

	return { foo }
}

...

const { foo } = useFoo(props)

return () => h('div', mergeProps({ ... }, foo.value), ['bar'])
```
