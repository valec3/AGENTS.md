# TypeScript React Component Template

type Props = {
  children?: React.ReactNode
}

export const Component = (props: Props) => {
  return <div>{props.children}</div>
}
