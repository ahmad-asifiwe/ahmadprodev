<template>
  <div class="contact-container">

    <div class="contact-card">

      <h1>Contact Us</h1>

      <form class="contact-form">

        <input type="text" placeholder="Your Name" />

        <input type="email" placeholder="Your Email" />

        <textarea placeholder="Write your message"></textarea>

        <button type="submit">
          Send Message
        </button>

      </form>

      <div class="info">
        <p>Email: info@gmail.com</p>
        <p>Phone: +250 700000000</p>
        <p>Location: Kigali, Rwanda</p>
      </div>

      <router-link to="/" class="back">
        Back Home
      </router-link>

    </div>

  </div>
</template>

<style scoped>
.contact-container{
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #e2e8f0;
}

.contact-card{
  width: 450px;
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0px 5px 20px rgba(0,0,0,0.15);
}

h1{
  text-align: center;
  margin-bottom: 20px;
}

.contact-form{
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input,
textarea{
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 15px;
}

textarea{
  height: 120px;
  resize: none;
}

button{
  background: #2563eb;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
}

button:hover{
  background: #1d4ed8;
}

.info{
  margin-top: 25px;
  line-height: 1.8;
  color: #475569;
}

.back{
  display: block;
  text-align: center;
  margin-top: 20px;
  text-decoration: none;
  color: #2563eb;
  font-weight: bold;
}
</style>