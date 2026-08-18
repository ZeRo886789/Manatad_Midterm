<script setup>
import { ref } from 'vue'

const emit = defineEmits(['submit-feedback'])

const studentName = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const rating = ref('')
const recomendation = ref('')
const feedback = ref('')

function submitForm() {
  const submittedFeedback = {
    name: studentName.value,
    studentId: studentId.value,
    email: email.value,
    course: course.value,
    rating: rating.value,
    recomendation: recomendation.value,
    feedback: feedback.value
  }

  emit('submit-feedback', submittedFeedback)
}
</script>

<template>
  <div>
    <h2>Student Feedback Form</h2>

    <form @submit.prevent="submitForm">

      <label>Student Name:</label>
      <input
        v-model="studentName"
        type="text"
        placeholder="Enter your name"
        required
      />

      <br><br>

      <label>Student ID:</label>
      <input
        v-model="studentId"
        type="text"
        placeholder="Enter your student ID"
        required
      />

      <br><br>

      <label>Email:</label>
      <input
        v-model="email"
        type="email"
        placeholder="Enter your email"
        required
      />

      <br><br>

      <label>Course:</label>
      <select v-model="course" required>
        <option value="" disabled>Select your course</option>
        <option value="BSIT">BSIT</option>
        <option value="BSC">BSC</option>
        <option value="BSA">BSA</option>
        <option value="BSTM">BSTM</option>
        <option value="BSCRIM">BSCRIM</option>
      </select>

      <br><br>

      <label>Rating:</label>
      <select v-model="rating" required>
        <option value="" disabled>Select a rating</option>
        <option value="1">1</option>
        <option value="2">2</option>
        <option value="3">3</option>
        <option value="4">4</option>
        <option value="5">5</option>
      </select>

      <br><br>

      <label>Recommendation:</label>
      <input
        v-model="recomendation"
        type="text"
        placeholder="Enter your recommendation"
        required
      />

      <br><br>

      <label>Feedback:</label>
      <textarea
        v-model="feedback"
        placeholder="Enter your feedback"
        required
      ></textarea>

      <br><br>

      <button type="submit">Submit Feedback</button>

    </form>
  </div>
</template>