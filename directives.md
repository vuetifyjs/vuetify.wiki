# Directives

## Method Naming
Any method that is used as a callback should be name **handler**.

```typescript
// CORRECT

const { handler, options } = typeof value === 'object'
	? value 
	: { handler: value, options: {} }

// INCORRECT

const { callback, options } = typeof value === 'object'
	? value 
	: { callback: value, options: {} }
```

Must export a named object

```typescript
function beforeMount (el, binding, vnode, prevVnode) {}
function mounted () {}
function beforeUpdate () {}
function updated () {}
function beforeUnmount () {}
function unmounted () {}

export const MyDirective = {
  beforeMount,
  mounted,
  beforeUpdate, // new
  updated,
  beforeUnmount, // new
  unmounted,
}
```

## Vue 3
> In 3.0, with fragments support, components can potentially have more than one root nodes. This creates an issue when a custom directive is used on a component with multiple root nodes.
...
So, the rule for custom directives on a component will be the same as other extraneous attributes: it is up to the child component to decide where and whether to apply it. When the child component uses v-bind="$attrs" on an inner element, it will apply any custom directives used on it as well.