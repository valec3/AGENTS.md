# Examples

- Simple API client:
  const api = { getUser: async (id) => (await fetch(`/api/user/${id}`)).json() }
