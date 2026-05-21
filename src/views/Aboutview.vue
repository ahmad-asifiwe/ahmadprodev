<template>
  <div class="about">

    <h1>About Our Platform</h1>

    <div class="cards">

      <div class="card">
        <h2>100+</h2>
        <p>Students</p>
      </div>

      <div class="card">
        <h2>20+</h2>
        <p>Courses</p>
      </div>

      <div class="card">
        <h2>15+</h2>
        <p>Teachers</p>
      </div>

    </div>

    <div class="skills">
      <h2>Skills You Can Learn</h2>

      <ul>
        <li>Vue.js</li>
        <li>HTML & CSS</li>
        <li>JavaScript</li>
        <li>Node.js</li>
      </ul>
    </div>

    <router-link to="/contact" class="btn">
      Contact Us
    </router-link>

  </div>
</template>

<style scoped>
.about{
  min-height: 100vh;
  padding: 40px;
  background: #f8fafc;
  text-align: center;
}

h1{
  color: #1e293b;
  margin-bottom: 40px;
}

.cards{
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}

.card{
  background: white;
  width: 200px;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0px 5px 15px rgba(0,0,0,0.1);
}

.card h2{
  color: #2563eb;
  font-size: 35px;
}

.skills{
  margin-top: 50px;
}

ul{
  list-style: none;
  padding: 0;
}

li{
  background: white;
  width: 200px;
  margin: 10px auto;
  padding: 12px;
  border-radius: 8px;
}

.btn{
  display: inline-block;
  margin-top: 30px;
  background: #2563eb;
  color: white;
  padding: 12px 20px;
  border-radius: 8px;
  text-decoration: none;
}
</style>