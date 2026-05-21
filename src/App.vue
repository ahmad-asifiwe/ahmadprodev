<template>
  <div>
    
    <nav class="navbar">
      <router-link to="/">Home</router-link>
      <router-link to="/about">About</router-link>
      <router-link to="/contact">Contact</router-link>
    </nav>

    <router-view />

  </div>
</template>

<style>
body{
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.navbar{
  background: #1e293b;
  padding: 20px;
  display: flex;
  justify-content: center;
  gap: 20px;
}

.navbar a{
  color: white;
  text-decoration: none;
  padding: 10px 18px;
  border-radius: 8px;
  transition: 0.3s;
}

.navbar a:hover{
  background: #2563eb;
}

.router-link-active{
  background: #2563eb;
}
</style>