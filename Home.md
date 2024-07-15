Welcome to the reactDoc wiki!
### useState 是 React 提供的一个内置 Hook
#### useState用法
`
function MyButton() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <button onClick={handleClick}>
      Clicked {count} times
    </button>
  );
}
`
从下往上看onclick事件绑定的handleClick事件，
setCount(count + 1)是useState的状态更新操作 count + 1
const[count, setCount] = useState(0) 是通过useState来定义count初始值为0，状态更新函数名为setCount



1. 起初，MyApp 的 count state 为 0 并传递给了两个子组件
2. 点击后，MyApp 将 count state 更新为 1，并将其传递给两个子组件
