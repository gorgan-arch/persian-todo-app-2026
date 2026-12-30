
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مدیریت کارهای من</title>
<style>
* { box-sizing: border-box; }
body {
  font-family: Tahoma, sans-serif;
  background: #f3f0ff;
  margin: 0;
  padding: 40px 15px;
  color: #292044;
}
.container {
  max-width: 550px;
  margin: auto;
  background: white;
  padding: 28px;
  border-radius: 18px;
  box-shadow: 0 8px 30px #34205b15;
}
h1 { text-align: center; color: #7045c5; }
.subtitle { text-align: center; color: #888; }
form { display: flex; gap: 8px; margin: 25px 0; }
input {
  flex: 1;
  min-width: 0;
  padding: 13px;
  border: 1px solid #ddd;
  border-radius: 9px;
  font-size: 15px;
}
button {
  border: 0;
  border-radius: 9px;
  padding: 12px 16px;
  cursor: pointer;
  background: #7045c5;
  color: white;
}
ul { padding: 0; list-style: none; }
li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 13px;
  margin: 10px 0;
  background: #f8f6fc;
  border-radius: 9px;
}
li span { flex: 1; overflow-wrap: anywhere; }
.done { text-decoration: line-through; color: #999; }
.delete { background: #e74c5c; padding: 8px 12px; }
#count { text-align: center; color: #777; }
</style>
</head>
<body>
<div class="container">
  <h1>📝 کارهای روزانه من</h1>
  <p class="subtitle">امروز یک قدم به هدفت نزدیک‌تر شو!</p>

  <form id="taskForm">
    <input id="taskInput" placeholder="کار جدید را بنویس..." required>
    <button type="submit">افزودن</button>
  </form>

  <ul id="taskList"></ul>
  <p id="count">۰ کار</p>
</div>

<script>
const form = document.getElementById("taskForm");
const input = document.getElementById("taskInput");
const list = document.getElementById("taskList");
const count = document.getElementById("count");

let tasks = JSON.parse(localStorage.getItem("tasks") || "[]");

function save() {
  localStorage.setItem("tasks", JSON.stringify(tasks));
  render();
}

function render() {
  list.innerHTML = "";

  tasks.forEach((task, index) => {
    const li = document.createElement("li");

    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";
    checkbox.checked = task.done;

    checkbox.addEventListener("change", () => {
      tasks[index].done = checkbox.checked;
      save();
    });

    const text = document.createElement("span");
    text.textContent = task.title;
    if (task.done) text.classList.add("done");

    const del = document.createElement("button");
    del.textContent = "حذف";
    del.className = "delete";

    del.addEventListener("click", () => {
      tasks.splice(index, 1);
      save();
    });

    li.append(checkbox, text, del);
    list.appendChild(li);
  });

  count.textContent = tasks.length + " کار ثبت شده";
}

form.addEventListener("submit", (event) => {
  event.preventDefault();

  const title = input.value.trim();
  if (!title) return;

  tasks.push({ title, done: false });
  input.value = "";
  save();
});

render();
</script>
</body>
</html>
