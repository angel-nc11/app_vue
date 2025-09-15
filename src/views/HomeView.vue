<template>
  <div class="user-form">
    <h2>Registrar Usuario</h2>
    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="nombre">Nombre completo:</label>
        <input 
          type="text" 
          id="nombre" 
          v-model="formData.nombre" 
          required 
          class="form-control"
          placeholder="Ingresa tu nombre completo"
        >
      </div>

      <div class="form-group">
        <label for="email">Email:</label>
        <input 
          type="email" 
          id="email" 
          v-model="formData.email" 
          required 
          class="form-control"
          placeholder="Ingresa tu email"
        >
      </div>

      <div class="form-group">
        <label for="password">Contraseña:</label>
        <input 
          type="password" 
          id="password" 
          v-model="formData.password" 
          required 
          class="form-control"
          placeholder="Crea una contraseña segura"
        >
      </div>

      <div class="form-group">
        <label for="rol">Rol:</label>
        <select 
          id="rol" 
          v-model="formData.rol" 
          required 
          class="form-control"
        >
          <option value="">selecciona un Rol </option>
          <option value="admin">admin</option>
          <option value="usuario">usuario</option>
        </select>
      </div>

      <!-- Botón para regresar -->
      <button 
        type="button"
        @click="goBack" 
        class="btn btn-secondary"
      >
        ← Regresar
      </button>

      <button 
        type="submit" 
        :disabled="loading" 
        class="btn btn-primary"
      >
        {{ loading ? 'Enviando...' : 'Registrar Usuario' }}
      </button>

      <div v-if="message" :class="['alert', messageType]">
        {{ message }}
      </div>
    </form>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'UserForm',
  data() {
    return {
      formData: {
        nombre: '',
        email: '',
        password: '',
        rol: ''
      },
      loading: false,
      message: '',
      messageType: '' // 'success' o 'error'
    };
  },
  methods: {
    async submitForm() {
      this.loading = true;
      this.message = '';
      

      try {
        const response = await axios.post('http://localhost:8000/api/usuarios/addUser', this.formData, {
          headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
          }
        });

        this.message = 'Usuario registrado exitosamente!';
        this.messageType = 'success';
        
        // Resetear formulario
        this.formData = {
          nombre: '',
          email: '',
          password: '',
          rol: ''
        };

      } catch (error) {
        console.error('Error al registrar:', error);
        this.message = error.response?.data?.message || 'Error al registrar usuario';
        this.messageType = 'error';
      } finally {
        this.loading = false;
      }
    },
    
    goBack() {
      // Función para regresar a la página anterior
      if (window.history.length > 1) {
        window.history.back();
      } else {
        // Si no hay historial, redirigir a una página por defecto
        window.location.href = '/';
      }
    }
  }
};
</script>

<style scoped>
.user-form {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #333;
}

.form-control {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
  box-sizing: border-box;
}

.form-control:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 5px rgba(0, 123, 255, 0.3);
}

.btn {
  padding: 12px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  width: 100%;
  margin-top: 10px;
  transition: background-color 0.3s ease;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background-color: #0056b3;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #5a6268;
}

.btn:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.alert {
  margin-top: 15px;
  padding: 10px;
  border-radius: 4px;
  text-align: center;
}

.success {
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.error {
  background-color: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

h2 {
  text-align: center;
  color: #333;
  margin-bottom: 20px;
}
</style>