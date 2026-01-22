<template>
  <div class="wrap">
    <!-- NAV -->
    <header class="nav">
      <h2>WEB</h2>
      <button @click="leads++">Simular lead</button>
    </header>

    <!-- HERO -->
    <section class="card">
      <h1>Soluciones tecnológicas para tu empresa</h1>
      <p>Mini landing hecha con Vue + Vite</p>
      <p><b>Leads:</b> {{ leads }}</p>
    </section>

    <!-- SERVICIOS -->
    <section class="card">
      <h3>Servicios</h3>
      <ul>
        <li v-for="s in servicios" :key="s">
          {{ s }}
          <button @click="seleccionar(s)">Elegir</button>
        </li>
      </ul>
      <p><b>Servicio elegido:</b> {{ servicio }}</p>
    </section>

    <!-- FORM -->
    <section class="card">
      <h3>Contacto</h3>
      <input v-model="nombre" placeholder="Tu nombre" />
      <button @click="enviar">Enviar</button>
      <p v-if="mensaje">{{ mensaje }}</p>
    </section>
  </div>
</template>

<script>
export default {
  data() {
    return {
      leads: 0,
      servicios: [
        'CloudPBX',
        'Contact Center',
        'CCTV',
        'IoT',
        'Software a medida'
      ],
      servicio: '—',
      nombre: '',
      mensaje: ''
    }
  },
  methods: {
    seleccionar(s) {
      this.servicio = s
    },
    enviar() {
      if (!this.nombre) {
        this.mensaje = '❌ Escribe tu nombre'
        return
      }
      this.mensaje = `✅ Gracias ${this.nombre}, te contactamos pronto`
      this.leads++
    }
  }
}
</script>

<style scoped>
.wrap{
  max-width: 980px;
  margin: 0 auto;
  padding: 24px;
  font-family: system-ui, Arial;
}

.nav{
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin-bottom: 18px;
  padding: 14px 16px;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  background: #fff;
}

.card{
  background:#fff;
  border: 1px solid #e5e7eb;
  padding: 18px;
  margin-bottom: 14px;
  border-radius: 12px;
}

h1{ margin: 0 0 8px; }
p{ margin: 6px 0; }

ul{ margin: 10px 0 0; padding-left: 18px; }
li{ margin: 6px 0; }

button{
  padding: 8px 12px;
  border-radius: 10px;
  border: 1px solid #d1d5db;
  background: #f9fafb;
  cursor:pointer;
}

button:hover{ background:#f3f4f6; }

input{
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid #d1d5db;
}
</style>
