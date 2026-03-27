<script setup>
import {ref} from 'vue'

const power = ref(0)
const direction = ref(1)
const isPlaying = ref(false)
const result = ref(null)

function animate() {
  if (!isPlaying.value) return

  power.value += direction.value * Math.random() * 5

  if (power.value >= 100 || power.value <= 0) {
    direction.value *= -1
  }
}

requestAnimationFrame(animate)

function starGame() {
  power.value = 0
  result.value = null
  isPlaying.value = true
  animate()
}

function hit() {
  if (!isPlaying.value) return

  isPlaying.value = false
  result.value = power.value
}
</script>

<template>
  <div class="game">
    <div class="power-bar">
      <div class="power-fill" :style="{width: power + '%'}"></div>
    </div>

    <button @click="hit" :disabled="!isPlaying">
      Ударить
    </button>

    <div v-if="result !==null ">
      Результат: {{ Math.round(result) }}
    </div>

    <button @click="startGame">
      Старт
    </button>
  </div>
</template>
