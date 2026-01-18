# Examples

- Presentational:
  export function UserCard({ user }) { return <div>{user.name}</div> }
- Container:
  export function UserContainer() {
    const user = useUserData();
    return <UserCard user={user} />
  }
