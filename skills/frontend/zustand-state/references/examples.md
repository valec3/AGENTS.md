# Examples

- Simple store:
  export const useStore = create(set => ({ count: 0, inc: () => set(s => ({ count: s.count + 1 })) }))
- Selector usage:
  const count = useStore(state => state.count)
