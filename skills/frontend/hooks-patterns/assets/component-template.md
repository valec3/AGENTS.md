# Hook Template

export function useCustomHook(initial) {
  const [state, setState] = React.useState(initial)
  // ...
  return [state, setState] as const
}
