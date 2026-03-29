<script setup>
import {computed, ref} from 'vue'
import bg from '../assets/bg_top.png'
import btn from '../assets/button.png'
import btn_a from '../assets/button_active.png'
import hm from '../assets/hammer.png'
import measure from '../assets/measure_main.png'
import ruby from '../assets/ruby.png'
import rbt_1 from '../assets/robot_1.png'
import rbt_2 from '../assets/robot_2.png'
import rbt_3 from '../assets/robot_3.png'
import scl from '../assets/scale.png'
import scl_1 from '../assets/scale-1.png'
import str_1 from '../assets/layer_glow.png'

const screen = ref('start')
const power = ref(0)
const isPlaying = ref(false)
const result = ref(null)
const segmentCount = 7
const powerTarget = ref(60)
const striking = ref(false)
const btnPressed = ref(false)
const showPressedPedestal = ref(false)
const impactHeld = ref(false)
const strikePower = ref(null)
const winPowerMin = 90

function isWinScore(value) {
  return value != null && Math.round(Number(value)) >= winPowerMin
}

const hammerClasses = computed(() => {
  const list = ['hammer_game__hammer']
  if (impactHeld.value) {
    list.push('hammer_game__hammer--impact')
    return list
  }
  if (striking.value) {
    list.push('hammer_game__hammer--strike')
    if (screen.value === 'game') list.push('hammer_game__hammer--ready')
    return list
  }
  if (screen.value === 'game') list.push('hammer_game__hammer--ready')
  return list
})

const footerBtnLabel = computed(() => {
  if (screen.value === 'result' && isWinScore(result.value)) {
    return 'ВОТ ЭТО СИЛА!<br>Ты выбил главный приз!<br><span class="hammer_game__footer_ruby">Рубин</span>'
  }
  if (screen.value === 'start') return 'Привет!<br>проверим твою силу!'
  if (screen.value === 'result') {
    return `Неплохо!<br>Попробуй ещё раз.`
  }
  return 'Жми на кнопку<br> в нужный момент!'
})

const footerBtnMessage = computed(() => {
  if (screen.value === 'game') return 'Удар!'
  return 'Новая игра'
})

const footerBtnColor = computed(() =>
    screen.value === 'game' ? 'hammer_game__footer_btn--yellow' : 'hammer_game__footer_btn--pink'
)

const meterFillPercent = computed(() => {
  if (screen.value === 'game') {
    if (striking.value && strikePower.value != null) return strikePower.value
    return power.value
  }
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

const btnBgImage = computed(() =>
    showPressedPedestal.value || screen.value === 'result' ? btn_a : btn
)

const robotAppearance = computed(() => {
  let src = rbt_1
  let mod = 'hammer_game__robot--v1'
  if (screen.value === 'result' && isWinScore(result.value)) {
    src = rbt_3
    mod = 'hammer_game__robot--v2'
  } else if (striking.value || impactHeld.value || screen.value === 'result') {
    src = rbt_2
    mod = 'hammer_game__robot--v2'
  }
  return {src, mod}
})

const footerCtaVisible = computed(() =>
  !(screen.value === 'game' && striking.value)
)

const isGemWin = computed(
  () => screen.value === 'result' && isWinScore(result.value)
)

function animate() {
  if (!isPlaying.value) return
  if (striking.value) {
    requestAnimationFrame(animate)
    return
  }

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
  strikePower.value = null
  striking.value = false
  btnPressed.value = false
  showPressedPedestal.value = false
  impactHeld.value = false
  isPlaying.value = true
  screen.value = 'game'
  animate()
}

function hit() {
  if (!isPlaying.value) return

  isPlaying.value = false
  result.value = strikePower.value ?? power.value
  strikePower.value = null
  btnPressed.value = false
  screen.value = 'result'
}

function startStrike() {
  if (!isPlaying.value || screen.value !== 'game' || striking.value) return
  strikePower.value = power.value
  striking.value = true
  btnPressed.value = true
  window.setTimeout(() => {
    btnPressed.value = false
  }, 160)
}

function onHammerAnimationEnd(ev) {
  if (ev.target !== ev.currentTarget) return
  const name = String(ev.animationName || '')
  if (!name.includes('hammerStrike')) return
  striking.value = false
  showPressedPedestal.value = true
  impactHeld.value = true
  hit()
}

function footerBtnAction() {
  if (screen.value === 'start' || screen.value === 'result') startGame()
  else if (screen.value === 'game') startStrike()
}

function towerSegmentClasses(index) {
  const classes = ['hammer_game__tower_segment', `hammer_game__tower_segment_${index}`]
  if (screen.value !== 'result' || result.value == null) {
    return classes
  }
  const p = result.value
  const litFromBottom = Math.min(
    segmentCount,
    Math.ceil((p / 100) * segmentCount)
  )
  const row = segmentCount - index + 1
  if (row <= litFromBottom) {
    classes.push('hammer_game__tower_segment--lit', `hammer_game__tower_segment--row${row}`)
  }
  return classes
}
</script>

<template>
  <div class="hammer_game__screen" :style="{ 'background-image': `url(${bg})` }">
    <div
      class="hammer_game__gem_slot"
      :class="{ 'hammer_game__gem_slot--win': isGemWin }"
    >
      <div class="hammer_game__gem_back" aria-hidden="true"></div>
      <div v-show="isGemWin" class="hammer_game__gem_victory_fx" aria-hidden="true">
        <img class="hammer_game__gem_str1" :src="str_1" alt=""/>
      </div>
      <img class="hammer_game__gem_icon" :src="ruby" alt=""/>
    </div>

    <div class="hammer_game__machine">
      <img class="hammer_game__measure" :src="measure" alt="Автомат Galaxy"/>

      <div class="hammer_game__tower_gauge">
        <div v-for="index in segmentCount" :key="index" :class="towerSegmentClasses(index)"></div>
      </div>
    </div>

    <img
        class="hammer_game__hammer"
        :class="hammerClasses"
        :src="hm"
        alt=""
        @animationend="onHammerAnimationEnd"
        @click="screen === 'game' && !striking && !impactHeld && startStrike()"
    />
    <img class="hammer_game__btn_bg" :class="{ 'hammer_game__btn_bg--pressed': btnPressed }" :src="btnBgImage" alt=""/>

    <div class="hammer_game__footer">
      <div class="hammer_game__scale_stack">
        <img class="hammer_game__scale" :src="scl" alt=""/>
        <div class="hammer_game__scale_track">
          <div class="hammer_game__scale_fill" :style="{ height: meterFillPercent + '%' }"></div>
          <div class="hammer_game__rectangle" :style="rectangleStyle"></div>
        </div>
        <img class="hammer_game__scale_front" :src="scl_1" alt=""/>
      </div>

      <div class="hammer_game__footer_center">
        <div v-show="footerCtaVisible" class="hammer_game__footer_cta_wrap">
          <p v-html="footerBtnLabel"></p>
          <div class="hammer_game__cta">
            <button type="button" class="hammer_game__btn" :class="footerBtnColor" @click="footerBtnAction">
              {{ footerBtnMessage }}
            </button>
          </div>
        </div>
      </div>

      <img class="hammer_game__robot" :class="robotAppearance.mod" :src="robotAppearance.src" alt=""/>
    </div>
  </div>
</template>
