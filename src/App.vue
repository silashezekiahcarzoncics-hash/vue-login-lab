<template>
  <div>
    
    <nav class="navbar navbar-dark bg-dark">
      <div class="container d-flex justify-content-between align-items-center">
        <span class="navbar-brand">Vue Login Lab</span>

        
        <div>
          <RouterLink class="text-light me-3" to="/">Home</RouterLink>
          <RouterLink class="text-light me-3" to="/login">Login</RouterLink>
          <RouterLink class="text-light" to="/dashboard">Dashboard</RouterLink>
        </div>
      </div>
    </nav>

  
    <main class="container py-4">
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
nav a {
  text-decoration: none;
}
nav a.router-link-exact-active {
  font-weight: bold;
  text-decoration: underline;
}
</style>

