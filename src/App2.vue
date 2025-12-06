<script setup lang="ts">
import { nextTick, onMounted, ref } from 'vue'

const name = ref('John Doe')
const status = ref('Active')
console.log(status.value)
const tasks = ref(['Task 1', 'Task 2', 'Task 3'])
const newTask = ref('')
const newTaskRef = ref<HTMLInputElement | null>(null)

const toggleStatus = () => {
  console.log('Current status:', status.value)
  if (status.value === 'Active') {
    status.value = 'Pending'
  } else if (status.value == 'Pending') {
    status.value = 'Inactive'
  } else {
    status.value = 'Active'
  }
}

const addTask = () => {
  if (newTask.value.trim() !== '') {
    tasks.value.push(newTask.value.trim())
    newTask.value = '' // Clear input field after adding task
    focusNewTaskInput()
  }
}

const deleteTask = (index: number) => {
  tasks.value.splice(index, 1)
}

const focusNewTaskInput = async () => {
  await nextTick()
  newTaskRef.value?.focus()
  console.log('Input field focused.')
}

const getTasks = async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=50')
    const data = await response.json()
    tasks.value = data.map((task: { title: string }) => task.title)
  } catch (error) {
    console.error('Error fetching tasks:', error)
  }
}

onMounted(() => {
  console.log('Component has been mounted.')

  getTasks()
  focusNewTaskInput()
})
</script>

<template>
  <div class="flex flex-col items-center mt-10">
    <h1 class="text-2xl">{{ name }}</h1>
    <p v-if="status === 'Active'" class="text-green-600">User is Active</p>
    <p v-else-if="status === 'Pending'" class="text-yellow-600">User is Pending</p>
    <p v-else class="text-red-700">User is Inactive</p>
    <button @click="toggleStatus" class="mt-3 px-4 py-2 bg-blue-500 text-white rounded-md">
      Change Status
    </button>
    <h3 class="text-xl my-3 font-bold">Tasks:</h3>
    <ul>
      <li v-for="(task, index) in tasks" :key="task" class="flex justify-between items-center p-1">
        <!-- Left-aligned div -->
        <div class="text-md grow text-left">{{ task }}</div>

        <!-- Right-aligned div -->
        <div class="text-sm">
          <button
            @click="deleteTask(index)"
            class="ml-4 px-1 py-0.2 bg-red-500 text-white rounded-md text-xs cursor-default hover:cursor-pointer"
          >
            X
          </button>
        </div>
      </li>
    </ul>
    <form @submit.prevent="addTask">
      <label for="newTask" class="block text-xl my-3">Add New Task:</label>
      <div>
        <input
          type="text"
          v-model="newTask"
          id="newTask"
          ref="newTaskRef"
          placeholder="New Task"
          class="border border-gray-300 rounded-md px-3 py-2 w-full"
        />
      </div>
      <div class="justify-center flex items-center">
        <button type="submit" class="px-4 py-2 bg-green-500 text-white rounded-md border-2 mt-2">
          Add Task
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped lang="scss">
h1 {
  color: red;
}
</style>
