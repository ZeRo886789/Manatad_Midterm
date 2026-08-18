<script setup>

import { ref } from 'vue'

import FeedbackForm from './components/FeedbackForm.vue'
import FeedbackDisplay from './components/FeedbackDisplay.vue'

const feedbackList = ref([])

function handleSubmitFeedback(data) {
  feedbackList.value.push(data)
}

</script>

<template>

  <div>

    <h1>Student Feedback System</h1>

    <FeedbackForm
      @submit-feedback="handleSubmitFeedback"
    />

    <FeedbackDisplay
      :feedback-list="feedbackList"
    />

  </div>

</template>