# Examples

- Example usage in a component:
  const schema = z.object({ id: z.string(), ok: z.boolean() })
  const data = { id: '123', ok: true }
  const result = schema.safeParse(data)
