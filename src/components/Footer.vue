<template>
  <footer>
    <p>POS Sederhana &copy; {{ currentYear }} - Sistem Kasir Mini</p>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
  data() {
    return {
      currentYear: new Date().getFullYear()
    }
  }
}
</script>

<style scoped>
footer {
  text-align: center;
  margin-top: 30px;
  color: #6c757d;
  font-size: 0.9rem;
  padding-top: 20px;
  border-top: 1px solid #e9ecef;
}
</style>