<template>
  
  
  <router-view/>
</template>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

.logo-header {
  margin-top: 16px;
  margin-bottom: 8px;
}
.logo-petit {
  width: 144px;
  height: auto;
  display: block;
  margin: 0 auto;
}

nav {
  padding: 30px 0;
  width: 100%;
  display: flex;
  justify-content: center;
  gap: 48px;
  background: transparent;
  box-sizing: border-box;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
  padding: 10px;
  border-radius: 4px;
}

nav a.router-link-exact-active {
  color: #0080ff;
  
}
</style>
