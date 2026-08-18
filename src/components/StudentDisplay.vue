<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  student: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="display">
    <h2>Submitted Student Information</h2>

    <p><strong>Student Name:</strong> {{ props.student.name }}</p>

    <p><strong>Student ID:</strong> {{ props.student.studentId }}</p>

    <p><strong>Email:</strong> {{ props.student.email }}</p>

    <p><strong>Course:</strong> {{ props.student.course }}</p>

    <p><strong>Year Level:</strong> {{ props.student.yearLevel }}</p>

    <p>
      <strong>Agreement:</strong>
      {{ props.student.agreement ? 'Confirmed' : 'Not Confirmed' }}
    </p>

    <p>
      <strong>Student Information:</strong>
      {{ props.student.information }}
    </p>
  </div>
</template>

<style scoped>
.display {
  margin-top: 25px;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  background: #fafafa;
}

.display h2 {
  margin-top: 0;
}

.display p {
  margin: 10px 0;
}
</style>