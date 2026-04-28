<template>
  <ion-app>
    <ion-content class="ion-padding">
      <div style="text-align: center; padding: 20px;">
        <h1>LocalVision</h1>
        <p>{{ message }}</p>
        
        <video v-if="showVideo" ref="video" autoplay playsinline muted 
               style="width: 100%; max-width: 400px; border-radius: 8px; margin: 20px 0;">
        </video>
        
        <div style="max-width: 400px; margin: 20px auto;">
          <ion-button expand="block" @click="startCamera" :disabled="loading" style="margin-bottom: 10px;">
            {{ cameraText }}
          </ion-button>
          
          <ion-button expand="block" @click="startDetection" 
                     :disabled="!cameraReady || detecting" 
                     color="success" 
                     style="margin-bottom: 10px;">
            Iniciar Detecció
          </ion-button>
          
          <ion-button expand="block" @click="stopDetection" 
                     :disabled="!detecting" 
                     color="danger">
            Aturar
          </ion-button>
        </div>
        
        <div v-if="predictions.length > 0" style="text-align: left; margin-top: 20px;">
          <h3>Resultats:</h3>
          <div v-for="pred in predictions" :key="pred.className" style="background: #f0f0f0; padding: 10px; margin: 5px 0; border-radius: 5px;">
            {{ pred.className }}: {{ (pred.probability * 100).toFixed(1) }}%
          </div>
        </div>
      </div>
    </ion-content>
  </ion-app>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { IonApp, IonContent, IonButton } from '@ionic/vue'

console.log('App loaded')

const video = ref(null)
const message = ref('Carregant...')
const loading = ref(false)
const cameraReady = ref(false)
const detecting = ref(false)
const showVideo = ref(false)
const cameraText = ref('Iniciar Càmera')
const predictions = ref([])

let model = null

onMounted(() => {
  console.log('Component mounted')
  message.value = 'Prem "Iniciar Càmera" per començar'
})

async function startCamera() {
  console.log('Camera button clicked!')
  try {
    loading.value = true
    cameraText.value = 'Carregant...'
    const stream = await navigator.mediaDevices.getUserMedia({ video: true })
    showVideo.value = true
    setTimeout(() => {
      if (video.value) {
        video.value.srcObject = stream
      }
    }, 100)
    cameraReady.value = true
    loading.value = false
    cameraText.value = 'Càmera Activada'
    message.value = 'Càmera activa!'
    console.log('Camera started')
  } catch (err) {
    console.error('Camera error:', err)
    loading.value = false
    cameraText.value = 'Iniciar Càmera'
    message.value = 'Error: ' + err.message
  }
}

function startDetection() {
  console.log('Detection clicked!')
  message.value = 'Detectant... (simulació)'
  detecting.value = true
  setTimeout(() => {
    predictions.value = [
      { className: 'Prova objecte', probability: 0.85 },
      { className: 'Test item', probability: 0.12 },
      { className: 'Exemple', probability: 0.03 }
    ]
    message.value = 'Detecció completada (simulació)'
    detecting.value = false
  }, 1500)
}

function stopDetection() {
  console.log('Stop clicked!')
  detecting.value = false
  message.value = 'Aturat'
}
</script>
