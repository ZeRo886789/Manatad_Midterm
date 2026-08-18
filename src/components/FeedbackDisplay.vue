<script setup>

defineProps({
  feedbackList: {
    type: Array,
    required: true
  }
})

</script>

<template>
  <div>
    <h2>Submitted Feedback</h2>

    <div
      v-for="(feedback, index) in feedbackList"
      :key="index"
    >
      <hr>

      <p>
        <strong>Student Name:</strong>
        {{ feedback.name }}
      </p>

      <p>
        <strong>Student ID:</strong>
        {{ feedback.studentId }}
      </p>

      <p>
        <strong>Email:</strong>
        {{ feedback.email }}
      </p>

      <p>
        <strong>Course:</strong>
        {{ feedback.course }}
      </p>

      <p>
        <strong>Rating:</strong>
        {{ feedback.rating }}
      </p>

      <p>
        <strong>Recommendation:</strong>
        {{ feedback.recomendation }}
      </p>

      <p>
        <strong>Feedback:</strong>
        {{ feedback.feedback }}
      </p>

    </div>

    <p v-if="feedbackList.length === 0">
      No feedback submitted yet.
    </p>

  </div>
</template>