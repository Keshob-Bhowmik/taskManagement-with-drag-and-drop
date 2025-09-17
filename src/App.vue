<template>
  <div id="app">
    <h1>Dynamic Kanban Board</h1>

    <!-- Add Column -->
    <div class="add-column">
      <input v-model="newColumnTitle" placeholder="New Column" />
      <button @click="addColumn">Add Column</button>
    </div>

    <!-- Kanban Columns -->
    <div class="kanban">
      <div 
        class="column" 
        v-for="column in columns" 
        :key="column.id"
        @dragover.prevent
        @drop="onDrop($event, column.id)"
      >
        <h2>{{ column.title }}</h2>

        <!-- Add Task -->
        <div class="add-task">
          <input v-model="newTaskTitle[column.id]" placeholder="New Task" />
          <button @click="addTask(column.id)">Add</button>
        </div>

        <!-- Tasks -->
        <div 
          class="task" 
          v-for="task in column.tasks" 
          :key="task.id"
          draggable="true"
          @dragstart="onDragStart($event, column.id, task.id)"
        >
          {{ task.title }}
          <button @click="editTask(column.id, task.id)">Edit</button>
          <button @click="deleteTask(column.id, task.id)">Delete</button>
        </div>
      </div>
    </div>
  </div>
</template>


<script setup>
import { ref, watch } from "vue";

// --- Reactive Columns from localStorage
const columns = ref(JSON.parse(localStorage.getItem("columns")) || [
  { id: 1, title: "To Do", tasks: [] },
  { id: 2, title: "In Progress", tasks: [] },
  { id: 3, title: "Done", tasks: [] }
]);

// --- Watch columns to save to localStorage automatically
watch(columns, (newColumns) => {
  localStorage.setItem("columns", JSON.stringify(newColumns));
}, { deep: true });

// --- Inputs
const newColumnTitle = ref("");
const newTaskTitle = ref({}); // Object to hold input for each column

// --- Add Column
function addColumn() {
  if (!newColumnTitle.value) return;
  const newId = columns.value.length ? Math.max(...columns.value.map(c => c.id)) + 1 : 1;
  columns.value.push({ id: newId, title: newColumnTitle.value, tasks: [] });
  newColumnTitle.value = "";
}

// --- Add Task
function addTask(columnId) {
  const title = newTaskTitle.value[columnId];
  if (!title) return;
  const column = columns.value.find(c => c.id === columnId);
  const newId = column.tasks.length ? Math.max(...column.tasks.map(t => t.id)) + 1 : 1;
  column.tasks.push({ id: newId, title });
  newTaskTitle.value[columnId] = "";
}

// --- Edit Task
function editTask(columnId, taskId) {
  const column = columns.value.find(c => c.id === columnId);
  const task = column.tasks.find(t => t.id === taskId);
  const newTitle = prompt("Update task title", task.title);
  if (newTitle !== null) task.title = newTitle;
}

// --- Delete Task
function deleteTask(columnId, taskId) {
  const column = columns.value.find(c => c.id === columnId);
  column.tasks = column.tasks.filter(t => t.id !== taskId);
}

// --- Drag & Drop
let draggedTask = ref(null);

function onDragStart(event, columnId, taskId) {
  draggedTask.value = { columnId, taskId };
}

function onDrop(event, toColumnId) {
  if (!draggedTask.value) return;

  const fromColumn = columns.value.find(c => c.id === draggedTask.value.columnId);
  const toColumn = columns.value.find(c => c.id === toColumnId);
  const taskIndex = fromColumn.tasks.findIndex(t => t.id === draggedTask.value.taskId);
  if (taskIndex === -1) return;

  const [task] = fromColumn.tasks.splice(taskIndex, 1);
  toColumn.tasks.push(task);

  draggedTask.value = null;
}
</script>


<style scoped>
#app {
  font-family: sans-serif;
  padding: 20px;
}
.kanban {
  display: flex;
  gap: 20px;
  margin-top: 20px;
}
.column {
  flex: 1;
  background: #f4f4f4;
  padding: 10px;
  border-radius: 8px;
  min-height: 300px;
}
.task {
  background: white;
  margin-bottom: 8px;
  padding: 8px;
  border-radius: 5px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: grab;
}
.add-task input {
  margin-right: 10px;
}
.add-task button {
  margin-left: 5px;
}
.add-column input {
  margin-right: 10px;
}
</style>
