- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
```javascript
1 import { useEffect, useRef, useState } from 'react';
2 import './CSS/Todo.css';
3 import TodoItems from './TodoItems';
4 let count = 0;
5 const Todo = () => {
6    const [todos, setTodos] = useState([]);
7    const inputRef = useRef(null);
8    const add = ()=>{
9        setTodos([...todos, {no:count++, text:inputRef.current.value, display:""}])
10        inputRef.current.value = "";
11        localStorage.setItem("todos_count", count);
12    }
13
14    useEffect(()=>{
15      setTodos(JSON.parse(localStorage.getItem("todos")))
16      count = localStorage.getItem("todos_count");
17    },[])
18
19    useEffect(()=>{
20       setTimeout(
21        ()=>{
22          console.log(todos);
23          localStorage.setItem("todos", JSON.stringify(todos))
24        },100) 
25      },[todos])
26  return (
27    <div className='todo'>
28      <div className="todo-header">To-Do List</div>
29        <div className="todo-add">
30            <input ref={inputRef} type="text"  placeholder='Add Task' className='todo-input'/>
31            <div onClick={()=>{add()}} className="todo-add-btn">ADD</div>
32        </div>
33        <div className="todo-list">
34            {todos.map((item, index)=>{
35              return <TodoItems key={index} setTodos={setTodos} no={item.no} display = {item.display}  text={item.text} />
36            })}
37        </div>
38    </div>
39  )
40 }
41
42 export default Todo
```