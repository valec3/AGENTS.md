# Examples

- Basic React props typing
  type Props = { name: string; age?: number }
  function UserCard({ name, age }: Props) { return <div>{name}{age}</div> }

- Generic utility type
  type Await<T> = T extends Promise<infer U> ? U : T
