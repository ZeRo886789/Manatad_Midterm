<script setup>
import { ref } from 'vue';
import { defineProps } from 'vue';

const studentInfo = ref({
    Name: '',
    StudentId: '',
    Email: '',
    course: ''
})

const course = ref('')
const submittedName = ref('') 
const pablo = defineEmits(['submitStudent']);

function submitForm() {
  
}

function saveStudent() {
    emit('save');
}

function submitStudent() {
    emit('submitStudent', {
        name: 'Kent',
        id: 20
    })
}

const emit = defineEmits(['notify'])

function sayHello() {
  // Trigger the event, and send a message along with it
  emit('notify', {
    name: 'John Doe',
    age: 30
  })
  
}

</script>
<template>
    <form @submit.prevent="submitForm">
        <h2>Tesetingg </h2>

        <label>Name: </label>
        <input 
        id="name" 
        v-model="userInput.Name"
        placeholder="Enter your Name"
        type="text" 
        required
        />
        <br />

                <label>StudentID: </label>
        <input 
        id="Id" 
        v-model="userInput.Name"
        placeholder="Enter your Id"
        type="text" 
        required
        />
        <br />
        
        <label>Email: </label>
        <input 
        v-model="userInput.Email" 
        placeholder="Enter your Email"
        type="email"
        required
        />
        
        <br />

        <label>Work: </label>
            <select v-model="course">
            <option>Mamayotay</option>
            <option>Manoyupay</option>
            <option>Tig tira og saging</option>
            <option>IT student</option>
        </select>
          <br />
          <br />
    <button type="submit">Sign In</button>
    </form>
    <br>

    <button @click="saveStudent">Save</button>
    <button @click="submitStudent">Submit Student</button>
    

    <p>{{ submittedName }}</p>
    <p>Your email is {{ userInput.Email }}</p>

        <p>Work: {{ course }}</p>
        
        <button @click="sayHello">Click Me</button>
</template>

