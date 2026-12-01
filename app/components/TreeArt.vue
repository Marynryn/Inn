<script setup lang="ts">
/**
 * Ёлка — картинки из public/tree.
 *
 * В баннере (presents) — ёлка с подарками у ствола. В окне их две, друг на
 * друге: ровная (та же, с подарками) стоит, пока ёлку не тронули, а с первого
 * удара её сменяет растрёпанная, что «трясётся». Обе грузятся сразу, чтобы
 * подмена не мигала пустым местом. Картинки неподвижны — качает обёртка
 * снаружи, целиком.
 *
 * bare — Гринч унёс украшения: поверх растрёпанной проявляется голая ёлка,
 * та же контур в контур. Её не грузят заранее — окно подгружает её само,
 * когда Гринч уже решил прийти.
 */
withDefaults(
  defineProps<{ presents?: boolean; shaking?: boolean; bare?: boolean }>(),
  { presents: false, shaking: false, bare: false },
);
</script>

<template>
  <img
    v-if="presents"
    class="tree-art"
    src="/tree/tree-banner.webp"
    width="360"
    height="588"
    alt="Новогодняя ёлка"
    draggable="false"
    decoding="async"
  />
  <span
    v-else
    class="tree-box"
    :class="{ 'is-shaking': shaking || bare, 'is-bare': bare }"
  >
    <img
      class="tree-img still"
      src="/tree/tree-banner.webp"
      width="360"
      height="588"
      alt="Новогодняя ёлка"
      draggable="false"
    />
    <img
      class="tree-img shook"
      src="/tree/tree-shake.webp"
      width="600"
      height="840"
      alt=""
      draggable="false"
    />
    <img
      v-if="bare"
      class="tree-img bare"
      src="/tree/tree-bare.webp"
      width="600"
      height="840"
      alt="Ёлка без украшений"
      draggable="false"
    />
  </span>
</template>

<style scoped>
.tree-art {
  display: block;
  width: 100%;
  height: auto;
  user-select: none;
  -webkit-user-drag: none;
}

/* Коробка по пропорциям растрёпанной ёлки; обе картинки — по высоте, низом
   к земле, так что при подмене ёлка не прыгает. */
.tree-box {
  position: relative;
  display: block;
  width: 100%;
  aspect-ratio: 600 / 840;
}

.tree-img {
  position: absolute;
  bottom: 0;
  left: 50%;
  height: 100%;
  width: auto;
  transform: translateX(-50%);
  user-select: none;
  -webkit-user-drag: none;
}

.shook,
.is-shaking .still {
  visibility: hidden;
}

.is-shaking .shook {
  visibility: visible;
}

/* Украшения исчезают разом: наряженная гаснет, голая проявляется. Звезда
   торчит над контуром — поэтому гасим и нижнюю, а не только кладём сверху. */
.is-bare .shook {
  opacity: 0;
  transition: opacity 0.45s ease;
}

.bare {
  animation: bare-in 0.45s ease both;
}

@keyframes bare-in {
  from {
    opacity: 0;
  }
}
</style>
