## Object properties

Vue object properties should always have a blank line between root level properties.

```tsx
// CORRECT
export default {
  props: {
    foo: String,
    bar: Boolean,
  },

  setup () {
    ...
  }
}

// INCORRECT
export default {
  props: {
    foo: String,
    bar: Boolean,
  },
  setup () {
    ...
  }
}
```

## Folder Structure

```tsx
--Component
  --mixins
  --components
    --SubComponent
      --index.ts
      --SubComponent.ts
  --util
  --index.ts
  --Component.sass
  --_variables.scss
  --Component.ts
```

## Naming conventions

Below is a guide on how things should be named.

### **Describing State**

When designating a specific state on a component such as being *active* or being *rtl* should be prefixed with **is**.

- **isActive**
- **isRtl**

Styles that correspond to a components state should be affixed with **—is-state**

- v-component—is-active
- v-component—is-rtl

When describing a collection of items or checking for the existence, prefix names with **has**.

- **hasItems**
- **hasLabel**

## Props

Properties have different conventions based upon their type and should be listed alphabetically with destructured props first. 

```tsx
import { ElevationProps } from 'vuetify/effects/elevatable'

const Component = {
  props: {
    ...ElevationProps(),
    propA: String,
    propB: Boolean,
  },

  setup () {
    ...
  },
}
```

**Boolean**

Is `false` by default, so no need to explicit mark it as such.

```jsx
export const Component = {
  props: {
    disabled: Boolean, // CORRECT
    readonly: {  // INCORRECT
      type: Boolean,
      default: false,
    }, 
  },
}
```

**Array**

Is a *function* that returns an array by default.

```jsx
export default {
  props: {
    items: { // CORRECT
      type: Array,
      default: () => ([]),
    },
    targets: Array, // INCORRECT
    value: { // INCORRECT
      type: Array,
      default: [],
    },
  },
}
```

**Object**

Is a *function* that returns an object by default.

```jsx
export default {
  props: {
    items: { // CORRECT
      type: Object,
      default: () => ({}),
    },
    targets: Object, // INCORRECT
    value: { // INCORRECT
      type: Object,
      default: {},
    },
  },
}
```

**Exclusive props**

Components that could be in 2 (3?) or more exclusive states (for example `boxed` or `outlined` `v-text-field` ) should have a one property to define the state instead of a set of boolean exclusive props.

```tsx
type Density = 'normal' | 'compact' | 'comfortable'

export default {
  props: {
    density: { // CORRECT
      type: String as PropType<Density>,
      default: 'normal',
    },
    compact: Boolean, // INCORRECT
    comfortable: Boolean, // INCORRECT
  },
}
```

# Setup

variable declarations should be as high as they possibly can be

should be alpha if possible

space between single line and multi line variable declarations

exceptions are classes and styles, should be last declared

```tsx
// CORRECT
setup (props, context) {
  const isActive = useInternal(props, context)
  const computedColor = computed(() => props.color || props.type)
  const hasText = computed(() => props.text || props.outlined)

  const colorData = computed(() => {
    return hasText.value 
      ? useTextColor(computedColor) 
      : useBackgroundColor(computedColor)
  })

  ...
}

// INCORRECT
setup (props, context) {
  const isActive = useInternal(props, context)
  const computedColor = computed(() => props.color || props.type)
  const hasText = computed(() => props.text || props.outlined)
  const colorData = computed(() => {
    return hasText.value 
      ? useTextColor(computedColor) 
      : useBackgroundColor(computedColor)
  })

  ...
}

// INCORRECT
setup (props, context) {
  const isActive = useInternal(props, context)
  const computedColor = computed(() => props.color || props.type)
  const hasText = computed(() => props.text || props.outlined)
  const colorData = computed(() => hasText.value ? useTextColor(computedColor) : useBackgroundColor(computedColor))

  ...
}
```

## Computed

### Classes

```tsx
type Classes = Record<string, boolean | undefined>
```

Should always be in alpha order with priority going to different types

- destructuring
- dynamic key
- string key

```tsx
// INCORRECT
const classes = computed((): Classes => ({
  'v-alert': true,
  'v-alert--border': Boolean(props.border),
  'v-alert--dense': props.dense,
  'v-alert--outlined': props.outlined,
  'v-alert--prominent': props.prominent,
  'v-alert--text': props.text,
  [`v-alert--border-${props.border}`]: !!props.border || undefined,
  ...(!props.coloredBorder ? colorData.value.colorClasses.value : {}),
}))
```

- Should always return a Classes type

### Styles

```tsx
type Dictionary<T> = Record<string, T>
type Styles = Dictionary<string | boolean | number | undefined>
```

Should always be in alpha order with priority going to different types:

- destructuring
- dynamic key
- string key

```tsx
const styles = computed((): Styles => ({
  ...colorData.value.colorStyles.value,
  [direction]: true,
  'height': convertToUnit(props.height),
})
```

- Should always return a Styles type
- Should always use convertToUnit where applicable

# Methods

Methods should have a descriptive name. If it is getting information, should be prefixed with **get.** If it is generating an element, it should be prefixed with **gen**.

# Imports

Multi-line imports should always come after single-line imports of the same type, e.g. Vue, Styles, Effects etc.

Single imports should always be on 1 line

multi-line imports should be alpha ordered

importing Vuetify components should always be destructured

```jsx
// Vue
import {
  ref,
  Ref,
  SetupContext,
  watch,
} from '@vue/composition-api'

// Styles
import './VComponent.sass'

// Components
import { VSheet } from '../VSheet'

// Effects
import { useInternal } from '../../effects/internal'
import { useTransition } from '../../effects/transition'
import {
  useBackgroundColor,
  useTextColor,
} from '../../effects/color'

// Utilities
import { deepEqual } from '../utils/helpers'

// Types
...
```

# Watchers

should always define arguments as val, oldVal

# Listeners

how do we merge listeners

util/mergeData

do we have props that can be reactive based upon if a listener exists

Not sure what this means but we already do some stuff with $listeners like change the cursor on v-icon

# Virtual Nodes

Below is a collection of guidelines for working with Virtual Nodes (VNode)

## Generators

Generators that conditionally return VNodes should use `null` if not truthy.

```tsx
genNode (): VNode | null {
  const node = this.$createElement(...)

	return this.conditional ? node : null
}
```

## Props

## Children

When pushing into render children arrays , should either be the `VNode`, `string` or `null`.

## Data

## Attributes

### Merging

Must use the mergeData function.

```tsx
import mergeData from '../../util/mergeData'

export default {
  render (h) {
    const data 
  }
}
```