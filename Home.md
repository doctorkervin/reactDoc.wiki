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
