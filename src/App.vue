<template>
  <div class="container">

    <h1>Finanzas personales</h1>

    <div class="totales">

  <div>
    <small>Ingresos</small>
    <strong class="ingreso">${{ totalIngresos }}</strong>
  </div>

  <div>
    <small>Gastos</small>
    <strong class="gasto">${{ totalGastos }}</strong>
  </div>

  <div>
    <small>Balance</small>
    <strong :class="balance >= 0 ? 'ingreso' : 'gasto'">
      ${{ balance }}
    </strong>
  </div>

</div>




    <!-- FORMULARIO -->
    <form @submit.prevent="guardarMovimiento">

      <input
        v-model="descripcion"
        placeholder="Descripción"
        required
      />

      <input
        v-model.number="monto"
        type="number"
        placeholder="Monto"
        required
      />

      <select v-model="tipo">
        <option value="ingreso">Ingreso</option>
        <option value="gasto">Gasto</option>
      </select>

   

      <button>{{ editIndex !== null ? "Actualizar" : "Guardar" }}</button>


    </form>

    <!-- LISTADO -->
    <ul>
      <li v-for="(item,index) in movimientos" :key="index">

  <div class="info">
    <small class="fecha">{{ item.fecha }}</small>
    <span>{{ item.descripcion }}</span>
  </div>

  <div>
    <strong :class="item.tipo">
      {{ item.tipo === 'gasto' ? '-' : '+' }}${{ item.monto }}
    </strong>

    <button class="mini" @click="editarMovimiento(index)">✏</button>
    <button class="mini" @click="eliminarMovimiento(index)">🗑</button>


  </div>
  
</li>

    </ul>
    <button @click="exportarExcel" style="margin-top:10px">
        Descargar Excel
    </button> 
    <br>
    <button @click="cerrarMes" style="margin-top:10px;background:#dc2626">
        Cerrar mes
    </button>

  </div>
</template>

<script setup>
import * as XLSX from "xlsx"


import { ref, onMounted, watch, computed } from "vue"

const descripcion = ref("")
const monto = ref("")
const tipo = ref("ingreso")
const editIndex = ref(null)

const movimientos = ref([])

const totalIngresos = computed(() =>
  movimientos.value
    .filter(m => m.tipo === "ingreso")
    .reduce((a,b)=> a + Number(b.monto),0)
)

const totalGastos = computed(() =>
  movimientos.value
    .filter(m => m.tipo === "gasto")
    .reduce((a,b)=> a + Number(b.monto),0)
)

const balance = computed(() => totalIngresos.value - totalGastos.value)



onMounted(() => {
  const data = localStorage.getItem("movimientos")

  if (data){
    movimientos.value = JSON.parse(data).map(m => ({
      ...m,
      fecha: m.fecha || new Date().toISOString().split("T")[0]
    }))
  }
})



watch(movimientos, () => {
  localStorage.setItem("movimientos", JSON.stringify(movimientos.value))
},{ deep:true })


function guardarMovimiento(){

  if(editIndex.value !== null){

    movimientos.value[editIndex.value] = {
      descripcion: descripcion.value,
      monto: monto.value,
      tipo: tipo.value,
      fecha:movimientos.value[editIndex.value].fecha
    }

    editIndex.value = null

  }else{

    movimientos.value.push({
      descripcion: descripcion.value,
      monto: monto.value,
      tipo: tipo.value,
      fecha:new Date().toISOString().split("T")[0]
    })

  }

  descripcion.value=""
  monto.value=""
}

function editarMovimiento(index){
  const mov = movimientos.value[index]

  descripcion.value = mov.descripcion
  monto.value = mov.monto
  tipo.value = mov.tipo

  editIndex.value = index
}

function eliminarMovimiento(index){
  if(confirm("¿Eliminar registro?")){
    movimientos.value.splice(index,1)
  }
}

function exportarExcel(){

  const data = movimientos.value.map(m => ({
    Fecha: m.fecha,
    Descripción: m.descripcion,
    Tipo: m.tipo,
    Monto: m.monto
  }))

  const hoja = XLSX.utils.json_to_sheet(data)
  const libro = XLSX.utils.book_new()

  XLSX.utils.book_append_sheet(libro, hoja, "Movimientos")

  XLSX.writeFile(libro, "finanzas-personales.xlsx")
}

function cerrarMes(){

  if(!movimientos.value.length){
    alert("No hay movimientos para cerrar este mes")
    return
  }

  exportarExcel()

  if(confirm("¿Seguro que deseas cerrar el mes? Esto borrará todos los movimientos.")){
    movimientos.value = []
    localStorage.removeItem("movimientos")
  }

}



</script>

<style>
body{
  background:#f3f4f6;
  font-family: Arial;
}

.container{
  max-width:400px;
  margin:40px auto;
  background:white;
  padding:25px;
  border-radius:12px;
  box-shadow:0 10px 25px rgba(0,0,0,.1);
}

h1{
  text-align:center;
  margin-bottom:20px;
  color:#128176; 
}

form{
  display:flex;
  flex-direction:column;
  gap:10px;
}

input,select,button{
  padding:10px;
  border-radius:6px;
  border:1px solid #ddd;
}

button{
  background:#2563eb;
  color:white;
  cursor:pointer;
}

ul{
  margin-top:20px;
  padding:0;
}

li{
  display:flex;
  justify-content:space-between;
  padding:8px 0;
  border-bottom:1px solid #eee;
}

.ingreso{
  color:green;
}

.gasto{
  color:red;
}

.totales{
  display:flex;
  justify-content:space-between;
  margin-bottom:20px;
  text-align:center;
}

.totales div{
  flex:1;
}

.mini{
  padding:4px 6px;
  margin-left:5px;
  font-size:12px;
}

.info{
  display:flex;
  flex-direction:column;
}

.fecha{
  font-size:11px;
  color:#888;
}



</style>
