<template>
  <div class="user-form-container">
    <div class="user-form-card">
      <!-- Botón de regresar -->
      <button 
        @click="goBack" 
        class="btn-back"
      >
        ← Regresar
      </button>

      <h2 class="form-title">Registrar Usuario</h2>
      
      <form @submit.prevent="submitForm" class="user-form">
        <div class="form-group">
          <label for="nombre">Nombre:</label>
          <input 
            type="text" 
            id="nombre" 
            v-model="formData.nombre" 
            required 
            class="form-control"
            placeholder="Ingresa tu nombre"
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
            <option value="">Selecciona un Rol</option>
            <option value="admin">Administrador</option>
            <option value="usuario">Usuario</option>
          </select>
        </div>

        <button 
          type="submit" 
          :disabled="loading" 
          class="btn-submit"
        >
          {{ loading ? 'Enviando...' : 'Registrar Usuario' }}
        </button>

        <!-- Mensaje de alerta -->
        <div v-if="message" :class="['alert-message', messageType]">
          {{ message }}
        </div>
      </form>
    </div>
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
        await axios.post('http://localhost:8000/api/usuarios/addUser', this.formData, {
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
      this.$router.push('/usuarios');
    }
  }
};
</script>

<style scoped>
.user-form-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 20px;
}

.user-form-card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  padding: 30px;
  width: 100%;
  max-width: 500px;
  position: relative;
}

.btn-back {
  background: none;
  border: none;
  color: #6c757d;
  font-size: 16px;
  cursor: pointer;
  padding: 8px 0;
  margin-bottom: 15px;
  transition: color 0.3s;
}

.btn-back:hover {
  color: #495057;
}

.form-title {
  text-align: center;
  color: #343a40;
  margin-bottom: 25px;
  font-weight: 600;
  font-size: 28px;
}

.user-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 8px;
  font-weight: 500;
  color: #495057;
}

.form-control {
  padding: 12px 15px;
  border: 1px solid #ced4da;
  border-radius: 6px;
  font-size: 16px;
  transition: all 0.3s;
}

.form-control:focus {
  outline: none;
  border-color: #6c5ce7;
  box-shadow: 0 0 0 3px rgba(108, 92, 231, 0.1);
}

.btn-submit {
  background-color: #6c5ce7;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 14px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s;
  margin-top: 10px;
}

.btn-submit:hover:not(:disabled) {
  background-color: #5649c0;
}

.btn-submit:disabled {
  background-color: #a29bfe;
  cursor: not-allowed;
}

.alert-message {
  padding: 12px 15px;
  border-radius: 6px;
  margin-top: 20px;
  font-weight: 500;
}

.alert-message.success {
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.alert-message.error {
  background-color: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

@media (max-width: 576px) {
  .user-form-card {
    padding: 20px;
  }
  
  .form-title {
    font-size: 24px;
  }
}
</style>