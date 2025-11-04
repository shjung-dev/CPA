<template>
  <div>
    <el-form ref="form" :model="form" label-width="120px" style="margin-top: 150px">
      <el-row :gutter="20">
        <el-col :span="16" id="centralise">
          <el-form-item label="Username">
            <el-input v-model="form.username"></el-input>
          </el-form-item>
        </el-col>
      </el-row>
      <el-row :gutter="20">
        <el-col :span="16" id="centralise">
          <el-form-item label="Password">
            <el-input v-model="form.password"></el-input>
          </el-form-item>
        </el-col>
      </el-row>
      <el-form-item id="centralise">
        <el-button type="primary" @click="onSubmit" id="login-button">Login</el-button>
        <el-button id="reset-button" @click="reset">Cancel</el-button>
        <p>No account? Sign up <a href="/signup" style="text-decoration: none; color:#df4354">here</a></p>
      </el-form-item>
    </el-form>
  </div>
</template>
<script>
import axios from 'axios'
export default {
  data() {
    return {
      form: {
        username: '',
        password: ''
      }
    }
  },
  methods: {
    onSubmit() {
      axios.post('http://localhost:8080/api/auth/signin', {
        username: this.form.username,
        password: this.form.password
      })
        .then(response => {
          localStorage.setItem('roles', response.data.roles)
          localStorage.setItem('user', JSON.stringify(response.data))
          this.$message({
            message: 'Successfully logged in!',
            type: 'success'
          })
          this.$router.push('/')
        })
        .catch(error => {
          this.$message({
            message: error.message,
            type: 'error'
          })
        })
    },
    reset() {
      this.form.username = ''
      this.form.password = ''
    }
  }
}
</script>
<style>
  #login-button{
    background-color: #df4354;
    border-color: #df4354;
  }
  #login-button:hover{
    opacity: 80%;
  }
  #centralise{
    margin-left:10%;
  }
  #reset-button:hover{
    background-color: rgba(223, 67, 84, 0.1);
    border-color: rgba(223, 67, 84, 0.1);
    color: #606266;
  }
</style>
