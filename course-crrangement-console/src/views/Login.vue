<template>
  <div class="wrapper">
    <div class="login-container">
      <!-- 添加logo -->
      <div class="login-logo">
        <img src="@/assets/logo.png" alt="校徽" class="logo-image">
        <div class="title">
          <h2 class="school-name">黄冈师范学院</h2>
        </div>
      </div>
      <div class="login-header">登录</div>
      <el-form :model="user" :rules="rules" ref="userForm" class="login-form">
        <el-form-item prop="userNo">
          <el-input size="medium" class="input-field" prefix-icon="el-icon-user" v-model="user.userNo"></el-input>
        </el-form-item>
        <el-form-item prop="password">
          <el-input size="medium" class="input-field" prefix-icon="el-icon-lock" show-password v-model="user.password"></el-input>
        </el-form-item>
        <el-form-item class="login-button">
          <el-button type="primary" size="medium" @click="login" :loading="loading">登录</el-button>
        </el-form-item>
      </el-form>
    </div>
  </div>
</template>

<script>
import {setRoutes} from "@/router";
export default {
  name: "Login",
  data() {
    return {
      user: {
        userNo:"",
        password:""
      },
      rules: {
        userNo: [
          { required: true, message: '请输入用户名', trigger: 'blur' },
          { min: 5, max: 14, message: '长度在 5到 14 个字符', trigger: 'blur' }
        ],
        password: [
          { required: true, message: '请输入密码', trigger: 'blur' },
          { min: 1, max: 20, message: '长度在 6到 20 个字符', trigger: 'blur' }
        ],
      },
      loading: false, // 添加 loading 状态
    }
  },
  methods: {
    login() {
      this.$refs['userForm'].validate((valid) => {
        if (valid) {  // 表单校验合法
          this.loading = true; // 开启 loading 状态

          this.request.post("/user/login", this.user).then(res => {
            if (res.code === '200') {
              localStorage.setItem("user", JSON.stringify(res.data))  // 存储用户信息到浏览器
              // 动态设置当前用户的路由
              setRoutes()
              this.$router.push("/")
              this.$message.success("登录成功")
            } else {
              this.$message.error(res.msg)
            }
          }).finally(() => {
            this.loading = false; // 关闭 loading 状态
          });
        }
      });
    }
  }
}
</script>


<style>
.wrapper {
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-image: url('../assets/login.jpg'); /* Replace with your image URL */
  background-size: cover;
  background-position: center;
  overflow: hidden;
}

.login-container {
  background-color: rgba(255, 255, 255, 0.9);
  width: 450px;
  min-height: 400px;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  backdrop-filter: blur(5px);
  -webkit-backdrop-filter: blur(5px);
  border: 1px solid rgba(255, 255, 255, 0.5);
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: all 0.3s ease;
}

.login-logo {
  text-align: center;
  margin-bottom: 30px;
  width: 100%;
}

.logo-image {
  width: 120px;
  height: 120px;
  object-fit: contain;
  margin-bottom: 15px;
}

.school-name {
  font-size: 24px;
  font-weight: 700;
  color: #2c3e50;
  margin: 0;
  line-height: 1.2;
  text-shadow: 0 1px 2px rgba(255, 255, 255, 0.8);
}

.login-header {
  margin: 10px 0 25px;
  text-align: center;
  font-size: 28px;
  font-weight: 700;
  color: #2c3e50;
  text-shadow: 0 1px 2px rgba(255, 255, 255, 0.8);
}

.login-form {
  width: 100%;
  margin-top: 10px;
}

.input-field {
  margin-bottom: 20px;
  width: 100%;
}

.login-button {
  margin-top: 25px;
  width: 100%;
}

.login-button .el-button {
  width: 100%;
  height: 40px;
  font-size: 16px;
  background-color: #4CAF50;
  border-color: #4CAF50;
  transition: all 0.3s ease;
}

.login-button .el-button:hover {
  background-color: #45a049;
  border-color: #45a049;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .login-container {
    width: 90%;
    padding: 20px;
  }
  
  .logo-image {
    width: 100px;
    height: 100px;
  }
  
  .school-name {
    font-size: 20px;
  }
  
  .login-header {
    font-size: 24px;
  }
}
</style>