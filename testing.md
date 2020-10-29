# :fire: Effects & Utilities

Should use nested describes to test each piece of functionality within the tested file

```typescript
// src/effects/__tests__/color.spec.ts

describe('color.ts', () => {
  describe('useTextColor', () => {
    it('should have proper classes' () => {
      ...
    })
  })
})
```