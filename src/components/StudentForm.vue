<script setup>
import { ref } from 'vue'

const studentName = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const yearLevel = ref('')
const agreement = ref(false)
const information = ref('')

const emit = defineEmits(['student-submitted'])

const submitForm = () => {
  const studentData = {
    name: studentName.value,
    studentId: studentId.value,
    email: email.value,
    course: course.value,
    yearLevel: yearLevel.value,
    agreement: agreement.value,
    information: information.value
  }

  emit('student-submitted', studentData)
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <h2>Student Registration Form</h2>

    <label>Student Name</label>
    <input
      type="text"
      v-model="studentName"
      required
    />

    <label>Student ID</label>
    <input
      type="text"
      v-model="studentId"
      required
    />

    <label>Email</label>
    <input
      type="email"
      v-model="email"
      required
    />

    <label>Course</label>
    <select v-model="course" required>
      <option value="">Select Course</option>
      <option value="BSIT">BSIT</option>
      <option value="BSCS">BSCS</option>
      <option value="BSIS">BSIS</option>
    </select>

    <label>Year Level</label>

    <div class="radio-group">
      <label>
        <input
          type="radio"
          value="1st Year"
          v-model="yearLevel"
          required
        />
        1st Year
      </label>

      <label>
        <input
          type="radio"
          value="2nd Year"
          v-model="yearLevel"
        />
        2nd Year
      </label>

      <label>
        <input
          type="radio"
          value="3rd Year"
          v-model="yearLevel"
        />
        3rd Year
      </label>

      <label>
        <input
          type="radio"
          value="4th Year"
          v-model="yearLevel"
        />
        4th Year
      </label>
    </div>

    <label class="checkbox">
      <input
        type="checkbox"
        v-model="agreement"
        required
      />
      I confirm that the information provided is correct.
    </label>

    <label>Student Information</label>
    <textarea
      v-model="information"
      rows="5"
      required
    ></textarea>

    <button type="submit">
      Submit
    </button>
  </form>
</template>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

h2 {
  margin-bottom: 10px;
}

input,
select,
textarea {
  padding: 10px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.radio-group {
  display: flex;
  gap: 15px;
  margin-bottom: 10px;
}

.radio-group label {
  display: flex;
  align-items: center;
  gap: 5px;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-bottom: 10px;
}

button {
  padding: 12px;
  border: none;
  border-radius: 5px;
  background: #333;
  color: white;
  cursor: pointer;
}

button:hover {
  background: #555;
}
</style>