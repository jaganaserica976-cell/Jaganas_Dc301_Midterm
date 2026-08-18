<script setup>
import { ref } from 'vue'
import StudentForm from './components/StudentForm.vue'
import StudentDisplay from './components/StudentDisplay.vue'

const studentData = ref({
  name: '',
  studentId: '',
  email: '',
  course: '',
  yearLevel: '',
  agreement: false,
  information: ''
})

const handleStudentSubmitted = (data) => {
  studentData.value = data
}
</script>

<template>
  <div class="container">
    <h1>Student Registration System</h1>

    <StudentForm @student-submitted="handleStudentSubmitted" />

    <StudentDisplay :student="studentData" />
  </div>
</template>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f2f2f2;
  margin: 0;
  padding: 20px;
}

.container {
  max-width: 700px;
  margin: auto;
  background: white;
  padding: 25px;
  border-radius: 10px;
}

h1 {
  text-align: center;
}
</style>
