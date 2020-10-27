# General

- [Comparison](#Comparison)
  - [Logical Operands](#Logical-Operands)
- [Undefined & Null](#Undefined-&-Null)
- [Import Order](#Import-Order)
- [Switching to the right](#Switching-to-the-right)
- [Iterating](#Iterating)
- [for...of](#for...of)
- [for...in](#for...in)
- [Maps & Sets](#Maps-&-Sets)
- [Tasks, Microtasks, Queues and Schedules](#Tasks,-Microtasks,-Queues-and-Schedules)
  - [requestAnimationFrame](#requestAnimationFrame)
  - [$nextTick](#$nextTick)
- [Early return](#Early-return)
- [Code complexity](#Code-complexity)
- [Abstraction](#Abstraction)
- [Async](#Async)
- [Objects](#Objects)

## Comparison

Keep block depth to a minimum. If at all possible, avoid nested if conditionals.

```javascript
// CORRECT
if (!comparison) return

if (variable) {
  for (const item of items) {}
} else if (variable2) {
  // Do something here
}

// INCORRECT
if (comparison) {
  if (variable) {
    for (const item in items) {}
  } else if (variable2) {
    // Do something here
  }
} else {
  return
}
```

## Logical Operands

Do not use operands to chain comparisons
```javascript
// CORRECT

if (cb) cb()
if (!cb || (cb === fn)) cb()

// INCORRECT

cb && cb()
(!cb || (cb === fn)) && cb()
```

Wrap comparisons in parenthesis.

```javascript
// CORRECT

if (this.showWeek && (day < daysInMonth)) { ... } 

// INCORRECT

if (this.showWeek && day < daysInMonth) { ... }
```

## Undefined & Null

Undefined is defined as a an absence of a reference. Null is defined as a reference to nothing. The best way to visualize this is with a regular object.

```javascript
const obj = {
  foo: null // we are initializing foo with a reference to nothing
  bar: undefined // this says bind foo to no reference, incorrect
}
```

This is also applicable when working with functions containing arguments that have no default values. It is assumed to be absent of a reference and should always `=== undefined` .

## Import Order

When importing into files, they should always be hierarchically structured to match this order:


```javascript
// Vue - anything pulling from vue or a vue library
// Styles
// Components
// Effects
// Directives
// Utilities
// Types
// Functions
```

## Switching to the right

As a way to spice up development, I like to challenge myself to write comments that reduce in length by 2 characters each line.

```javascript
// When writing comments, each
// subsequent line should be
// 2 letters less than the
// one that came before.
```

This is not a must. Do not create a fluff sentence to make it work. If it doesn't make sense, don't do it.

## Iterating

All iterations should be done with `for...of` or `for...in` .

## For...of

```javascript
const obj = { foo: true, bar: false }
const arr = [true, false]

for (const key in obj) {} // CORRECT
Object.keys(obj).forEach(key => {}) // INCORRECT

for (const item of arr) {} // CORRECT
arr.forEach(item => {}) // INCORRECT

for (const val of Object.values(obj)) {} // CORRECT
Object.values(obj).forEach(value => {}) // INCORRECT
```

There are a few reasons for this. It promotes a more useful iteration method that consistently matches or beats forEach in performance, supports asynchronous actions and provides a (subjectively) cleaner interface for skipping logic in an iteration or breaking it altogether.


```javascript
async function asyncFunction (val) {}
const arr = ['foo', 'bar', 'fizz', 'buzz']

// for...of
for (const val of arr) {
  if (val === 'bar') continue // skip
  else if (val === 'fizz') break // stop
  else await asyncFunction(val) // await
}

// forEach
arr.forEach(val => {
  if (val === 'bar') return // skip
  // NO SUPPORT FOR LOOP CANCELLATION
  // NO ASYNC SUPPORT
})
```

## For...in

> :warning: For in loops should only be used on objects due to their performance implications.

## Maps & Sets

Soon...

## Tasks, Microtasks, Queues and Schedules

There are 4 types that are defined as a task, microtask, queue or schedule:
- requestAnimationFrame
- $nextTIck
- setTimeout
- Promise

## requestAnimationFrame

Used for waiting on an animation before the next *repaint.* Should *always* use **window** when calling.

```javascript
const el = document.createElement('div')
el.style.width = 0
el.style.height = 0

document.appendChild(el)

window.requestAnimationFrame(() => {
	el.height = '100px'
	el.width = '100px'
})
```

## $nextTick

Used when waiting for data to render. An example of this would be triggering an update to a model when **it itself** is updating. It will be put into microTask queue and have access to the updated DOM (via $ref), but before the browser render again.

```javascript
export default {
  name: 'My Component',

  setup () {
    
  }
}
```

## Early return

Opt for code structure that returns as soon as possible.

```javascript
// CORRECT
if (condition) return 'foo'
if (condition2) return 'bar'
// Return must have a blank line above
return 'fizz'

// INCORRECT
const variable = ''

if (condition) {
  variable = 'foo'
} else if (condition2) {
  variable = 'bar'
} else {
  variable = 'fizz'
}

return variable
```

Ternary operators within conditionals should always be on new lines regardless of length.

```javascript
// CORRECT
if (condition) {
  return a ? b : c
}

return d

// INCORRECT
if (condition) return a ? b : c

return d
```

## Code complexity

if possible, all variables should be declared at the start of block In alpha order.

```javascript
// CORRECT
function foo () {
  const foo = 'bar'
  const bar = 'foo'

	if (conditional) {}

  ...

  return foo
}

// INCORRECT

function foo () {
  const foo = 'bar'

	if (conditional) {}

  const bar = 'foo'

  ...

  return foo
}
```

Variables should have a blank line after the last declaration.

```javascript
// CORRECT
const variable = 'foo'

if (variable) {}

// INCORRECT
const variable = 'foo'
if (variable) {}
```

Conditionals should have a blank line after their closing bracket.

```javascript
// CORRECT
const foo = 'bar'

if (foo) {
  this.fizzBuzz()
}

this.fizz = 'buzz'

// INCORRECT
const foo = 'bar'

if (foo) {
  this.fizzBuzz()
}
this.fizz = 'buzz'
```

Vue object properties should have a blank line between

## Abstraction

Soon...

## Async

> :warning: async / await should not be used within components.

```javascript
// CORRECT
{
  mounted () {
    this.$nextTick(() => {
			...
		})
  }
}

// INCORRECT
{
  async mounted () {
		await this.$nextTick()

		...
  }
}
```

## Objects

async / await should not be used within components.

```javascript
// CORRECT
{ dark: true }

{
	theme: { dark: true },
}

// INCORRECT
{
	dark: true,
}

{ theme: { dark: true } }
```