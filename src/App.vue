<template>
  <div class="outer">
    <div class="card shadow-lg p-5 main-card">

      <h2 class="text-center mb-4 text-primary fw-bold">
        Employee Management System
      </h2>

      <form @submit.prevent="saveEmployee">
        <div class="form-row">

          <input v-model="emp.employeeId" class="form-control rounded-pill big-input" placeholder="Emp ID" required />

          <input v-model="emp.name" class="form-control rounded-pill big-input" placeholder="Name" required />

          <input v-model="emp.designation" class="form-control rounded-pill big-input" placeholder="Designation" required />

          <input v-model="emp.department" class="form-control rounded-pill big-input" placeholder="Department" required />

          <input v-model="emp.salary" type="number" class="form-control rounded-pill big-input" placeholder="Salary" required />

          <button class="btn btn-gradient rounded-pill big-btn">
            {{ emp.id ? "Update" : "Add" }}
          </button>

        </div>
      </form>

      <div class="table-responsive mt-4">
        <table class="table table-hover text-center align-middle">
          <thead class="table-primary">
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Designation</th>
              <th>Department</th>
              <th>Salary</th>
              <th>Actions</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="e in employees" :key="e.id">
              <td>{{ e.employeeId }}</td>
              <td class="fw-semibold">{{ e.name }}</td>
              <td>{{ e.designation }}</td>
              <td>{{ e.department }}</td>
              <td>₹ {{ e.salary }}</td>
              <td>
                <button class="btn btn-warning btn-sm me-2 rounded-pill px-3" @click="editEmployee(e)">Edit</button>
                <button class="btn btn-danger btn-sm rounded-pill px-3" @click="deleteEmployee(e.id)">Delete</button>
              </td>
            </tr>

            <tr v-if="employees.length === 0">
              <td colspan="6" class="text-muted py-4">No employees found</td>
            </tr>
          </tbody>
        </table>
      </div>

    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      api: "https://69f71617a72f01a951b9b498.mockapi.io/employees",
      employees: [],
      emp: {
        employeeId: "",
        name: "",
        designation: "",
        department: "",
        salary: ""
      }
    };
  },

  mounted() {
    this.getEmployees();
  },

  methods: {
    async getEmployees() {
      const res = await axios.get(this.api);
      this.employees = res.data;
    },

    async saveEmployee() {
      if (this.emp.id) {
        await axios.put(`${this.api}/${this.emp.id}`, this.emp);
      } else {
        await axios.post(this.api, this.emp);
      }
      this.resetForm();
      this.getEmployees();
    },

    editEmployee(e) {
      this.emp = { ...e };
    },

    async deleteEmployee(id) {
      await axios.delete(`${this.api}/${id}`);
      this.getEmployees();
    },

    resetForm() {
      this.emp = {
        employeeId: "",
        name: "",
        designation: "",
        department: "",
        salary: ""
      };
    }
  }
};
</script>

<style>
html, body, #app {
  height: 100%;
  margin: 0;
  width: 100%;
  justify-content: center;
}

.outer {
  height: 100%;
  width:1000px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding:40px;
  left-margin: 200px;
  background: linear-gradient(to right, #eef2f3, #dfe9f3);
}

.main-card {
  width: 100%;
  max-width: 1500px;
  border-radius: 25px;
}

.form-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
}

.big-input {
  min-width: 160px;
  flex: 1;
  height: 45px;
  padding: 10px 15px;
}

.big-btn {
  min-width: 120px;
  height: 45px;
}

.btn-gradient {
  background: linear-gradient(45deg, #4facfe, #00f2fe);
  border: none;
  color: white;
  font-weight: 600;
}

.btn-gradient:hover {
  opacity: 0.9;
}

.table th {
  font-weight: 600;
}
</style>