<script setup>
import {ref} from 'vue'
import bg from '../assets/bg_top.png'
import btn from '../assets/button.png'
import btn_a from '../assets/button_active.png'
import hm from '../assets/hammer.png'
import glow from '../assets/layer_glow.png'
import measure from '../assets/measure_main.png'
import prize from '../assets/prize_glow.png'
import ruby from '../assets/ruby.png'
import rbt_1 from '../assets/robot_1.png'
import rbt_2 from '../assets/robot_2.png'
import rbt_3 from '../assets/robot_3.png'
import scl from '../assets/scale.png'
import scl_1 from '../assets/scale-1.png'

const screen = ref('start')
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

  requestAnimationFrame(animate)
}

function startGame() {
  power.value = 0
  result.value = null
  isPlaying.value = true
  screen.value = 'game'
  animate()
}

function hit() {
  if (!isPlaying.value) return

  isPlaying.value = false
  result.value = power.value
  screen.value = 'result'
}
</script>

<template>
  <div class="screen" :style="{ backgroundImage: `url(${bg})` }">

    <div v-if="screen === 'start'" class="start-screen">

      <img class="prize" :src="prize" alt="prize"/>
      <img class="ruby" :src="ruby" alt="ruby">

      <div class="machine">
        <img class="glow" :src="glow" alt="glow"/>
        <img class="measure" :src="measure" alt="measure">
      </div>

      <img class="hammer" :src="hm" alt="hammer">
      <img class="scale" :src="scl" alt="slc">
      <img class="scale_1" :src="scl_1" alt="scl">
      <img class="robot" :src="rbt_1" alt="robot_1">
      <img class="btn" :src="btn" @click="startGame" alt="start_button"/>

      <div class="bottom">
        <p>Привет!<br>проверим твою силу!</p>
        <button class="btn-star">
          Новая игра
        </button>
      </div>
    </div>

    <div v-else-if="screen === 'game'" class="game-screen">
      <div class="power-bar">
        <div class="power-fill" :style="{ height: power + '%'}"></div>
      </div>
      <img class="hammer active" :src="hm" @click="hit" alt="hammer">
    </div>

    <div v-else class="result-screen">
      <p>Сила: {{ Math.round(result) }}</p>
      <img class="btn" :src="btn" @click="startGame" alt="button">
    </div>

  </div>
</template>
