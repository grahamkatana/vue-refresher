<script setup>
import axios from 'axios';
import { ref, onMounted } from 'vue'

const count = ref(0);
const name = ref('');
const todos = ref([
  'Clean the house',
  'Wash the car',
  'Do the dishes',
  'Work on the project',
  'Go to the gym',
  'Read a book',
])
const addTodo = () =>{
  if(name.value.trim().length > 0){
    todos.value.push(name.value);
    name.value = '';
  }
}

const removeTodo = (index) =>{
  todos.value.splice(index, 1);
}
onMounted(async () =>{
  console.log('Mounted');
  const response = await axios.get('https://jsonplaceholder.typicode.com/todos');
  todos.value = response.data.slice(0, 100).map(todo => todo.title);
  console.log(response.data);

})
  
</script>

<template>


  <div class="card">
    <form @submit.prevent="addTodo">
      <div class="card-body">
        <h5 class="card-title">Todo List</h5>
      </div>
      <div class="form-group">
        <input type="text" class="form-control" v-model="name" placeholder="Add a new todo">
      

      </div>
      <button type="submit" class="btn btn-primary">Add Todo</button>
    </form>
    <ul class="list-group">
      <li class="list-group-item" v-for="(todo, index) in todos" :key="index">
        {{ todo }}
        <button class="btn btn-danger" @click="removeTodo(index)">X</button>
      </li>
    </ul>
   
 
  </div>
</template>

<style scoped>
btn {
  margin-right: 10px;
  padding: 2;
}
btn-danger {
  background-color: red;
}



</style>
