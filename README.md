# To-Do-List
for remembering works
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>To-Do List</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:linear-gradient(135deg,#4facfe,#00f2fe);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    width:400px;
    background:#fff;
    padding:25px;
    border-radius:15px;
    box-shadow:0 10px 20px rgba(0,0,0,0.2);
}

h1{
    text-align:center;
    margin-bottom:20px;
    color:#333;
}

.input-box{
    display:flex;
    margin-bottom:20px;
}

input{
    flex:1;
    padding:12px;
    border:2px solid #ddd;
    border-radius:8px;
    outline:none;
    font-size:16px;
}

button{
    margin-left:10px;
    padding:12px 18px;
    border:none;
    border-radius:8px;
    background:#007bff;
    color:white;
    cursor:pointer;
    font-size:15px;
}

button:hover{
    background:#0056b3;
}

ul{
    list-style:none;
}

li{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:12px;
    margin:10px 0;
    background:#f2f2f2;
    border-radius:8px;
}

.task{
    cursor:pointer;
    flex:1;
}

.completed{
    text-decoration:line-through;
    color:gray;
}

.delete{
    background:red;
    padding:8px 12px;
}

.delete:hover{
    background:darkred;
}
</style>

</head>
<body>

<div class="container">
    <h1>📝 To-Do List</h1>

    <div class="input-box">
        <input type="text" id="taskInput" placeholder="Enter a task">
        <button onclick="addTask()">Add</button>
    </div>

    <ul id="taskList"></ul>
</div>

<script>

let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

function saveTasks(){
    localStorage.setItem("tasks",JSON.stringify(tasks));
}

function displayTasks(){

    const taskList=document.getElementById("taskList");
    taskList.innerHTML="";

    tasks.forEach((task,index)=>{

        let li=document.createElement("li");

        let span=document.createElement("span");
        span.className="task";
        span.innerText=task.text;

        if(task.completed){
            span.classList.add("completed");
        }

        span.onclick=function(){
            tasks[index].completed=!tasks[index].completed;
            saveTasks();
            displayTasks();
        }

        let del=document.createElement("button");
        del.innerText="Delete";
        del.className="delete";

        del.onclick=function(){
            tasks.splice(index,1);
            saveTasks();
            displayTasks();
        }

        li.appendChild(span);
        li.appendChild(del);

        taskList.appendChild(li);

    });

}

function addTask(){

    let input=document.getElementById("taskInput");
    let text=input.value.trim();

    if(text===""){
        alert("Please enter a task");
        return;
    }

    tasks.push({
        text:text,
        completed:false
    });

    input.value="";

    saveTasks();

    displayTasks();

}

displayTasks();

</script>

</body>
</html>
