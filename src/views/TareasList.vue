<template>
  <div>
    <button @click="goBack" class="btn-back">
      ← Regresar
    </button>

    <v-data-table
      :items="filtered"
      :headers="headers"
      :loading="loading"
      class="elevation-1"
    >
      <template #no-data>
        <div class="pa-6 text-center">No hay tareas para mostrar.</div>
      </template>
    </v-data-table>
  </div>
</template>

<script>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import api from '@/services/api'

export default {
  name: 'TareasList',
  props: {
    id: {
      type: Number,
      required: true
    }
  },
  setup(props) {
    const router = useRouter()
    const items = ref([])
    const loading = ref(false)

    const headers = [
    
      { title: 'Título', value: 'titulo' },
      { title: 'Descripción', value: 'descripcion' },
      { title: 'Estado', value: 'estado' },
      { title: 'Fecha Creación', value: 'created_at' },
      { title: 'Fecha Vencimiento', value: 'fecha_vencimiento' }
    ]
    const fetchTareas = async () => {
        loading.value = true
        try {
        const { data } = await api.get(`/tareas/user/${props.id}`)
        items.value = data
        console.log('Tareas del usuario:', items.value)
    } catch (error) {
        console.error('Error fetching tasks:', error)
    } finally {
        loading.value = false
    }
    }

    const formatDate = (dateString) => {
      if (!dateString) return ''
      return new Date(dateString).toLocaleDateString('es-ES', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric'
      })
    }

    const filtered = computed(() => {
      return items.value.map(tarea => ({
        ...tarea,
        created_at: formatDate(tarea.created_at),
        fecha_vencimiento: formatDate(tarea.fecha_vencimiento)
      }))
    })

    const goBack = () => {
      router.back()
    }

    onMounted(() => {
      fetchTareas()
    })

    return {
      items,
      loading,
      headers,
      filtered,
      goBack
    }
  }
}
</script>

<style scoped>
.btn-back {
  margin-bottom: 20px;
  padding: 10px 15px;
  background-color: #f0f0f0;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.btn-back:hover {
  background-color: #e0e0e0;
}
</style>