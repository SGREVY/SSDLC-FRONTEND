<template>
  <div class="page">
    <!-- Sección para crear un nuevo incidente -->
    <div class="new-incidence">
      <h2>Nuevo Incidente</h2>
      <form @submit.prevent="addIncidence">
        <input v-model="newIncidence.type" placeholder="Tipo" required />
        <input v-model="newIncidence.location" placeholder="Ubicación" required />
        <textarea v-model="newIncidence.description" placeholder="Descripción" required></textarea>
        <button type="submit">Agregar</button>
      </form>
    </div>

    <!-- Sección de incidencias -->
    <div class="incidence-list">
      <h2>Mis Incidencias</h2>
      <button @click="logout" class="logout-button">Cerrar Sesión</button>

      <div v-if="incidences.length">
        <div v-for="i in incidences" :key="i.id" class="incidence-item">
          <h3>
            {{ i.type }}
            <span class="status" :class="i.status">{{ i.status }}</span>
          </h3>
          <p><strong>Ubicación:</strong> {{ i.location }}</p>
          <p>{{ i.description }}</p>
          <p v-if="i.attachment">
            <a :href="getFileUrl(i.attachment)" target="_blank">Ver adjunto</a>
          </p>
          <small>Registrado el: {{ formateDate(i.created_at) }}</small>
        </div>
      </div>
      <p v-else>No hay incidencias registradas.</p>
    </div>

    <!-- Sección de reportes exportables -->
    <div class="reports-export">
      <h2>Reportes Exportables</h2>
      <div class="export-buttons">
        <button @click="exportPDF">Exportar PDF</button>
        <button @click="exportExcel">Exportar Excel</button>
      </div>

      <table v-if="incidences.length" class="reports-table">
        <thead>
          <tr>
            <th>ID</th>
            <th>Tipo</th>
            <th>Ubicación</th>
            <th>Descripción</th>
            <th>Estado</th>
            <th>Fecha</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="r in incidences" :key="r.id">
            <td>{{ r.id }}</td>
            <td>{{ r.type }}</td>
            <td>{{ r.location }}</td>
            <td>{{ r.description }}</td>
            <td>{{ r.status }}</td>
            <td>{{ formateDate(r.created_at) }}</td>
          </tr>
        </tbody>
      </table>
      <p v-else>No hay reportes para exportar.</p>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, onMounted } from 'vue'
import axios from '@/api/axios'
import { useUserStore } from '@/stores/user'
import { useRouter } from 'vue-router'
import jsPDF from 'jspdf'
import autoTable from 'jspdf-autotable' // <-- importante
import * as XLSX from 'xlsx'

const incidences = ref([])
const newIncidence = reactive({ type: '', location: '', description: '' })
const archivo = ref(null)

const userStore = useUserStore()
const router = useRouter()

// Obtener incidencias al montar
onMounted(async () => {
  try {
    const res = await axios.get('/api/reports')
    incidences.value = res.data
  } catch (error) {
    console.error('Error al obtener reportes:', error)
    router.push('/login')
  }
})

// Manejar cambio de archivo
const onFileChange = (e) => {
  archivo.value = e.target.files[0]
}

// Guardar incidencia en Laravel
const addIncidence = async () => {
  try {
    await axios.get('/sanctum/csrf-cookie')

    const formData = new FormData()
    formData.append('type', newIncidence.type)
    formData.append('location', newIncidence.location)
    formData.append('description', newIncidence.description)
    if (archivo.value) formData.append('attachment', archivo.value)

    const res = await axios.post('/api/reports', formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
    })

    incidences.value.push(res.data)
    newIncidence.type = ''
    newIncidence.location = ''
    newIncidence.description = ''
    archivo.value = null
  } catch (error) {
    console.error('Error al guardar incidencia:', error.response || error)
  }
}

// Cerrar sesión
const logout = async () => {
  await userStore.logout()
  router.push('/login')
}

// Obtener URL de archivo
const getFileUrl = (path) => `http://127.0.0.1:8000/storage/${path}`

// Formatear fecha
const formateDate = (datetime) => new Date(datetime).toLocaleDateString()

// Exportar PDF con jsPDF + autoTable
const exportPDF = () => {
  const doc = new jsPDF()
  doc.setFontSize(18)
  doc.setTextColor(55, 65, 81)
  doc.text('Reporte de Incidencias', 14, 20)

  const tableColumn = ['ID', 'Tipo', 'Ubicación', 'Descripción', 'Estado', 'Fecha']
  const tableRows = incidences.value.map((r) => [
    r.id,
    r.type,
    r.location,
    r.description,
    r.status.charAt(0).toUpperCase() + r.status.slice(1),
    formateDate(r.created_at),
  ])

  autoTable(doc, {
    head: [tableColumn],
    body: tableRows,
    startY: 30,
    theme: 'striped',
    headStyles: { fillColor: [59, 130, 246], textColor: 255, fontStyle: 'bold' },
    bodyStyles: { fontSize: 10, textColor: [55, 65, 81] },
    alternateRowStyles: { fillColor: [243, 244, 246] },
  })

  doc.save('reporte_incidencias.pdf')
}

// Exportar Excel
const exportExcel = () => {
  const tableData = incidences.value.map((r) => ({
    ID: r.id,
    Tipo: r.type,
    Ubicación: r.location,
    Descripción: r.description,
    Estado: r.status,
    Fecha: formateDate(r.created_at),
  }))
  const worksheet = XLSX.utils.json_to_sheet(tableData)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, 'Reportes')
  XLSX.writeFile(workbook, 'reporte_incidencias.xlsx')
}
</script>

<style scoped>
.page {
  max-width: 900px;
  margin: 2rem auto;
  padding: 2rem;
  font-family: 'Inter', sans-serif;
  background-color: #f0fdf4; /* Verde muy claro */
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* Formulario de nuevo incidente */
.new-incidence {
  background: #ffffff;
  padding: 2rem;
  width: 100%;
  border-radius: 12px;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s;
  text-align: center;
}
.new-incidence:hover {
  transform: translateY(-3px);
}
.new-incidence h2 {
  margin-bottom: 1.5rem;
  color: #065f46; /* Verde oscuro */
}
.new-incidence input,
.new-incidence textarea {
  width: 90%;
  margin: 0.8rem 0;
  padding: 0.8rem 1rem;
  border-radius: 10px;
  border: 1px solid #d1fae5; /* Verde muy claro */
  transition: border-color 0.2s;
}
.new-incidence input:focus,
.new-incidence textarea:focus {
  border-color: #10b981; /* Verde brillante */
  outline: none;
}
.new-incidence button {
  padding: 0.75rem 2rem;
  background: #10b981; /* Verde brillante */
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.2s;
}
.new-incidence button:hover {
  background: #059669; /* Verde más oscuro */
}

/* Botón de cerrar sesión */
.logout-button {
  background-color: #047857; /* Verde oscuro */
  color: white;
  padding: 0.5rem 1rem;
  border: none;
  margin-bottom: 2rem;
  border-radius: 10px;
  cursor: pointer;
  transition: background 0.2s;
}
.logout-button:hover {
  background-color: #065f46;
}

/* Lista de incidencias */
.incidence-item {
  background: #ffffff;
  padding: 1.5rem;
  margin-bottom: 1rem;
  border-left: 6px solid #10b981;
  border-radius: 12px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.05);
  width: 100%;
}

/* Estado de incidencias */
.status {
  font-size: 0.85rem;
  margin-left: 0.8rem;
  padding: 0.3rem 0.7rem;
  border-radius: 6px;
  text-transform: uppercase;
  font-weight: 600;
}
.status.pending {
  background: #d9f99d;
  color: #365314;
}
.status.in_review {
  background: #6ee7b7;
  color: #064e3b;
}
.status.resolved {
  background: #34d399;
  color: #065f46;
}

/* Exportación de reportes */
.reports-export {
  margin-top: 3rem;
  background: #ffffff;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
  width: 100%;
  text-align: center;
}
.export-buttons {
  margin-bottom: 1.5rem;
}
.export-buttons button {
  margin: 0.3rem;
  padding: 0.6rem 1.5rem;
  border: none;
  color: white;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.2s;
}
.export-buttons button:first-child {
  background: #10b981;
}
.export-buttons button:first-child:hover {
  background: #059669;
}
.export-buttons button:nth-child(2) {
  background: #047857;
}
.export-buttons button:nth-child(2):hover {
  background: #065f46;
}

/* Tabla de reportes */
.reports-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 1rem;
}
.reports-table th,
.reports-table td {
  border: 1px solid #d1fae5;
  padding: 0.75rem;
  text-align: left;
}
.reports-table th {
  background: #d1fae5;
  color: #065f46;
  font-weight: 600;
}
.reports-table tr:nth-child(even) {
  background: #f0fdf4;
}

/* Responsive */
@media (max-width: 768px) {
  .new-incidence,
  .reports-export {
    padding: 1rem;
  }
  .export-buttons button {
    width: 100%;
  }
}
</style>
