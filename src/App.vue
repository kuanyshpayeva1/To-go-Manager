<script setup>
import { ref, watch, computed } from "vue";

const newTask = ref("");
const tasks = ref(JSON.parse(localStorage.getItem("tasks")) || []);
const filter = ref("all"); // all | active | completed
const editingTask = ref(null);
const editingText = ref("");

// Тапсырма қосу
function addTask() {
  if (newTask.value.trim() === "") return;
  tasks.value.unshift({
    id: Date.now(),
    text: newTask.value,
    done: false,
  });
  newTask.value = "";
}

// Тапсырма өшіру
function deleteTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id);
}

// Тапсырманы редактировать
function startEdit(task) {
  editingTask.value = task.id;
  editingText.value = task.text;
}
function saveEdit(task) {
  if (editingText.value.trim() === "") return;
  task.text = editingText.value;
  editingTask.value = null;
  editingText.value = "";
}

// Filter арқылы көрсету
const filteredTasks = computed(() => {
  if (filter.value === "active") return tasks.value.filter((t) => !t.done);
  if (filter.value === "completed") return tasks.value.filter((t) => t.done);
  return tasks.value;
});

// LocalStorage сақтау
watch(
  tasks,
  (val) => {
    localStorage.setItem("tasks", JSON.stringify(val));
  },
  { deep: true }
);
</script>

<template>
  <div class="min-h-screen bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 flex items-center justify-center p-6">
    <div class="w-full max-w-lg bg-white/90 backdrop-blur-md shadow-2xl rounded-2xl p-6">
      <h1 class="text-3xl font-extrabold text-center mb-6 text-indigo-700">✨ To-Do Manager</h1>

      <!-- Жаңа тапсырма енгізу -->
      <div class="flex mb-4">
        <input
          v-model="newTask"
          @keyup.enter="addTask"
          placeholder="Жаңа тапсырма..."
          class="flex-1 border border-indigo-300 rounded-l-xl p-3 outline-none focus:ring-2 focus:ring-indigo-400"
        />
        <button
          @click="addTask"
          class="bg-indigo-500 text-white px-5 rounded-r-xl hover:bg-indigo-600 transition"
        >
          ➕
        </button>
      </div>

      <!-- Filter батырмалар -->
      <div class="flex justify-center gap-2 mb-4">
        <button
          @click="filter = 'all'"
          :class="['px-3 py-1 rounded-full text-sm font-medium transition',
            filter === 'all' ? 'bg-indigo-500 text-white' : 'bg-gray-200 hover:bg-gray-300']"
        >
          Барлығы
        </button>
        <button
          @click="filter = 'active'"
          :class="['px-3 py-1 rounded-full text-sm font-medium transition',
            filter === 'active' ? 'bg-indigo-500 text-white' : 'bg-gray-200 hover:bg-gray-300']"
        >
          Орындамаған
        </button>
        <button
          @click="filter = 'completed'"
          :class="['px-3 py-1 rounded-full text-sm font-medium transition',
            filter === 'completed' ? 'bg-indigo-500 text-white' : 'bg-gray-200 hover:bg-gray-300']"
        >
          Орындалған
        </button>
      </div>

      <!-- Статистика -->
      <div class="text-center text-sm text-gray-600 mb-4">
        Барлығы: <b>{{ tasks.length }}</b> | Орындалған: <b>{{ tasks.filter(t => t.done).length }}</b>
      </div>

      <!-- Тапсырма тізімі -->
      <ul>
        <li
          v-for="task in filteredTasks"
          :key="task.id"
          class="flex justify-between items-center bg-white shadow-sm p-3 mb-2 rounded-lg border border-gray-200 hover:shadow-md transition"
        >
          <!-- Егер редактировать режимде болса -->
          <div v-if="editingTask === task.id" class="flex-1 flex gap-2">
            <input
              v-model="editingText"
              @keyup.enter="saveEdit(task)"
              class="flex-1 border rounded-lg p-2 outline-none focus:ring-2 focus:ring-indigo-400"
            />
            <button @click="saveEdit(task)" class="text-green-600 hover:text-green-800">💾</button>
            <button @click="editingTask = null" class="text-gray-400 hover:text-gray-600">✖</button>
          </div>

          <!-- Егер редактировать емес болса -->
          <div v-else class="flex items-center gap-2 flex-1">
            <input type="checkbox" v-model="task.done" class="w-4 h-4 text-indigo-500" />
            <span
              :class="{ 'line-through text-gray-400': task.done }"
              class="flex-1"
            >
              {{ task.text }}
            </span>
          </div>

          <!-- Батырмалар -->
          <div v-if="editingTask !== task.id" class="flex gap-2">
            <button @click="startEdit(task)" class="text-indigo-500 hover:text-indigo-700">✏️</button>
            <button @click="deleteTask(task.id)" class="text-red-500 hover:text-red-700">🗑️</button>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>
