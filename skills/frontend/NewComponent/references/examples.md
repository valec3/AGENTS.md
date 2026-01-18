# Examples

- Simple functional component template:
  export function HelloWorld() { return <div>Hello</div>; }

- Custom hook example:
  function useCounter(initial = 0) { const [n, set] = useState(initial); return [n, () => set(n+1)]; }
