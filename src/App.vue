<script setup lang="ts">
import {ref} from 'vue';
import Soma from './components/soma.vue'
import Sub from './components/sub.vue';
import Div from './components/div.vue';
import Multi from './components/multi.vue';

let showSoma = ref(false);
let showSub = ref(false);
let showMulti = ref(false);
let showDiv = ref(false);

function soma(){
  showSoma.value = true;
  showDiv.value = false;
  showMulti.value = false;
  showSub.value = false;
}
function div(){
  showSoma.value = false;
  showDiv.value = true;
  showMulti.value = false;
  showSub.value = false;
}
function multi(){
  showSoma.value = false;
  showDiv.value = false;
  showMulti.value = true;
  showSub.value = false;
}
function sub(){
  showSoma.value = false;
  showDiv.value = false;
  showMulti.value = false;
  showSub.value = true;
}




</script>

<template>
  <h1>Calculadora</h1>
  <p>
  Execute as quatro operações basicas
  </p>

  <div>
    <h2>Escolha as operações</h2>

    <button @click="soma">+</button>

    <button @click="sub">-</button>

    <button @click="multi">x</button>

    <button @click="div">/</button>
  </div>

  <Soma v-if="showSoma"/>
  <Sub v-if="showSub"/>
  <Div v-if="showDiv"/>
  <Multi v-if="showMulti"/>

</template>


<style scoped>



h1 {
  margin-top: 0;
  color: #2c3e50;
  font-size: 1.8rem;
}

p {
  color: #666666;
  font-size: 0.95rem;
  margin-bottom: 1.5rem;
}

h2 {
  font-size: 1.1rem;
  color: #444444;
  margin-bottom: 1rem;
}

div {
  margin-bottom: 1.5rem;
}

button {
  width: 50px;
  height: 50px;
  margin: 0 6px;
  font-size: 1.25rem;
  font-weight: bold;
  color: #ffffff;
  background-color: #4ea8de;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
}

button:hover {
  background-color: #4895ef;
  transform: translateY(-2px);
}



</style>
