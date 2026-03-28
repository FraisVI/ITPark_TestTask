<script setup>
import {computed, ref} from 'vue'
import bg from '../assets/bg_top.png'
import btn from '../assets/button.png'
import hm from '../assets/hammer.png'
import measure from '../assets/measure_main.png'
import prize from '../assets/prize_glow.png'
import ruby from '../assets/ruby.png'
import rbt_1 from '../assets/robot_1.png'
import scl from '../assets/scale.png'
import scl_1 from '../assets/scale-1.png'

const screen = ref('start')
const power = ref(0)
const direction = ref(1)
const isPlaying = ref(false)
const result = ref(null)
const segmentCount = 7
const powerTarget = ref(60)
const footerBtnLabel = computed(() =>
    screen.value === 'start'
        ? 'Привет!<br>проверим твою силу!'
        : 'Жми на кнопку<br> в нужный момент!'
)

const footerBtnMessage = computed(() =>
    screen.value === 'start' ? 'Новая игра' : 'Удар!'
)

const footerBtnColor = computed(() =>
    screen.value === 'start' ? 'hammer_game__footer_btn--pink' : 'hammer_game__footer_btn--yellow'
)

const meterFillPercent = computed(() => {
  if (screen.value === 'game') return power.value
  if (screen.value === 'result') return result.value ?? 0
  return 0
})

const rectangleStyle = computed(() => {
  const p = meterFillPercent.value
  const usable = 145
  return {
    bottom: `${(p / 100) * usable}px`,
  }
})

function animate() {
  if (!isPlaying.value) return

  if (Math.random() < 0.05) {
    powerTarget.value = Math.floor(Math.random() * 100) + 1
  }
  const k = 0.05
  power.value += (powerTarget.value - power.value) * k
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

function footerBtnAction() {
  if (screen.value === 'start') startGame()
  else if (screen.value === 'game') hit()
}
</script>

<template>
  <div class="hammer_game__screen" :style="{ 'background-image': `url(${bg})` }">
    <img class="hammer_game__prize" :src="prize" alt=""/>
    <div class="hammer_game__gem_slot">
      <div class="hammer_game__gem_back" aria-hidden="true"></div>
      <img class="hammer_game__gem_icon" :src="ruby" alt=""/>
    </div>

    <div class="hammer_game__machine">
      <img class="hammer_game__measure" :src="measure" alt="Автомат Galaxy"/>

      <div class="hammer_game__tower_gauge">
        <div v-for="index in segmentCount" :key="index" :class="'hammer_game__tower_segment_' + (index)"></div>
      </div>
    </div>

    <img class="hammer_game__btn_bg" :src="btn" alt=""/>


    <div v-if="screen === 'start'" class="hammer_game__start_screen">
      <img class="hammer_game__hammer" :src="hm" alt=""/>
    </div>

    <div v-else-if="screen === 'game'" class="hammer_game__game_screen">
      <img class="hammer_game__hammer hammer_game__hammer--active" :src="hm" alt="hammer" @click="hit"/>
    </div>

    <div v-else class="hammer_game__result_screen">
      <p>Сила: {{ Math.round(result) }}</p>
      <img class="hammer_game__result_btn" :src="btn" alt="button" @click="startGame"/>
    </div>

    <div class="hammer_game__footer">
      <div class="hammer_game__scale_stack">
        <img class="hammer_game__scale" :src="scl" alt=""/>
        <div class="hammer_game__scale_track">
          <div class="hammer_game__scale_fill" :style="{height :meterFillPercent + '%' }"></div>
          <div class="hammer_game__rectangle" :style="rectangleStyle"></div>
        </div>
        <img class="hammer_game__scale_front" :src="scl_1" alt=""/>
      </div>

      <div class="hammer_game__footer_center">
        <p v-html="footerBtnLabel"></p>
        <div class="hammer_game__cta">
          <button type="button" class="hammer_game__btn" :class="footerBtnColor" @click="footerBtnAction">
            {{ footerBtnMessage }}
          </button>
        </div>
      </div>

      <img class="hammer_game__robot" :src="rbt_1" alt=""/>
    </div>
  </div>
</template>
