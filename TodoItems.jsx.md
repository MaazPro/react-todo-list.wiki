- Line 1: Imports the styles defined in the 'TodoItems.css' file. 
- Line 2: Imports an image file named 'tick.png' from the 'Assets' directory. 
- Line 3: Imports an image file named 'cross.png' from the 'Assets' directory. 
- Line 4: Imports an image file named 'not_tick.png' from the 'Assets' directory.
- Line 5: `({no, display, text, setTodos})` Uses object destructuring to extract specific properties from the props object. This component expects to receive four props: `no`, `display`, `text`, and `setTodos`.
   - `no`: Represents a numerical identifier or index for the todo item.
   - `display`: Likely a boolean indicating whether the todo item should be displayed or not.
   - `text`: Contains the text or content of the todo item.
   - `setTodos`: Function that can update the state of the todos in the parent component. This is a common pattern in React for handling state changes.
- Line 7 - 11: Defines a function named deleteTodo that takes a parameter `no`, representing the unique identifier of a todo item.
   - `let data = JSON.parse(localStorage.getItem("todos"))`: Retrieves the current state of todos from the local storage. It assumes that the todos are stored in the local storage under the key "todos".
   - `data = data.filter((todo) => todo.no !== no);`: Uses the `filter` method to create a new array (data) that includes all todos except the one with the specified `no`. This effectively removes the todo item identified by `no`.
   - `setTodos(data);`: Updates the state of todos using the setTodos function. state-setting function passed down as a prop from a parent component. The new state (`data`) reflects the removal of the todo item identified by `no`.
- Line 13:  Defines a function named `toggle` that takes a parameter `no`, presumably representing the unique identifier of a todo item.
- Line 14: Retrieves the current state of todos from the local storage. It assumes that the todos are stored in the local storage under the key "todos".
- Line 15: Iterates through the array of todos (`data`) to find the todo item with the specified `no`.
- Line 16: Checks if the current todo item's identifier matches the provided `no`.
- Line 17: Checks if the current display style is empty.
- Line 18: If the display style is empty, sets it to "line-through" (indicating a strikethrough style).
- Line 19 - 21: If the display style is already set, resets it to an empty string (removing the strikethrough style).
- Line 22: Exits the loop once the matching todo item is found and its display style is toggled.
- Line 25: Updates the state of todos using the `setTodos` function. A state-setting function passed down as a prop from a parent component. The new state (`data`) reflects the updated display style of the toggled todo item.
- Line 28: The component returns JSX, representing the structure and content to be rendered.
- Line 29: The outermost `<div>` has a class name 'todoitems'. This serves as a container for the todo item.
- Line 30: Represents the container for the todo item. It has a dynamic class name based on the `display` prop. The `onClick` event is set to invoke the `toggle` function with the `no` prop when clicked.
- Line 31: Conditionally renders an image inside the todo item container based on the `display` prop. If `display` is an empty string, it shows the 'not_tick' image; otherwise, it shows the 'tick' image.
- Line 32: Displays the text content of the todo item inside a `<div>` with the class 'todoitems-text'.
- Line 34: Displays an image (delete icon) with a click event that invokes the `deleteTodo` function with the `no` prop when clicked. The image source is determined by the 'cross' import.

```javascript
1 import './CSS/TodoItems.css';
2 import tick from './Assets/tick.png';
3 import cross from './Assets/cross.png';
4 import not_tick from './Assets/not_tick.png';
5 const TodoItems = ({no, display, text, setTodos}) => {
6 
7  const deleteTodo = (no)=>{
8    let data = JSON.parse(localStorage.getItem("todos"))
9    data = data.filter((todo)=>todo.no!== no);
10    setTodos(data);
11    }
12
13  const toggle= (no)=>{
14    let data = JSON.parse(localStorage.getItem("todos"))
15    for(let i = 0; i < data.length; i++){
16      if(data[i].no === no){
17        if(data[i].display === ""){
18          data[i].display = "line-through";
19        }else{
20          data[i].display = "";
21        }
22        break;
23      }
24    }
25    setTodos(data);
26  }
27
28  return (
29    <div className='todoitems'>
30      <div className={`todoitems-container ${display}`} onClick={()=>{toggle(no)}}>
31        {display === "" ? <img src={not_tick} alt="" /> : <img className='tick-img' src={tick} alt="" />}
32        <div className="todoitems-text">{text}</div>
33      </div>
34          <img id = "image" className='todoItems-cross-icon' onClick={()=>{deleteTodo(no)}} src={cross} alt="" />
35    </div>
36  )
37 }
38
39 export default TodoItems
```