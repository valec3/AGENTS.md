# Examples

- Simple custom hook:
  function useCounter(init=0){ const [n,set] = React.useState(init); const inc = () => set(n+1); return [n, inc]; }

- useEffect data fetch pattern:
  useEffect(() => { fetchData().then(setData); }, []);
