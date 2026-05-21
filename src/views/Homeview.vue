

<template>
  <div class="home-container">

    <div class="card">
      <h1>Student Registration</h1>

      <form class="form">

        <input type="text" placeholder="Enter your name" />

        <input type="email" placeholder="Enter your email" />

        <input type="password" placeholder="Enter password" />

        <select>
          <option>Select Course</option>
          <option>Vue.js</option>
          <option>React</option>
          <option>Node.js</option>
        </select>

        <button type="submit">Register</button>

      </form>

      <router-link to="/about" class="link-btn">
        Go To About Page
      </router-link>

    </div>

  </div>
</template>

<style scoped>
.home-container{
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(to right, #2563eb, #7c3aed);
}

.card{
  width: 400px;
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0px 5px 20px rgba(0,0,0,0.2);
}

h1{
  text-align: center;
  margin-bottom: 20px;
  color: #1e293b;
}

.form{
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input,
select{
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 15px;
}

button{
  padding: 12px;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  transition: 0.3s;
}

button:hover{
  background: #1d4ed8;
}

.link-btn{
  display: block;
  margin-top: 20px;
  text-align: center;
  text-decoration: none;
  color: #2563eb;
  font-weight: bold;
}
</style>