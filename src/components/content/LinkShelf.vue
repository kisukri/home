<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import PhCaretLeft from '~icons/ph/caret-left-bold'
import PhCaretRight from '~icons/ph/caret-right-bold'
import { site } from '@/config/site'

const groups = site.linkGroups
const active = ref(0)
const current = computed(() => groups[active.value] ?? groups[0])

const MAX_COLUMNS = 6
const columns = Math.min(MAX_COLUMNS, Math.max(1, ...groups.map((g) => g.links.length)))

const overflowing = computed(() => (current.value?.links.length ?? 0) > MAX_COLUMNS)
const rail = ref<HTMLElement | null>(null)
const atStart = ref(true)
const atEnd = ref(true)

function measure() {
  const el = rail.value
  if (!el) return
  atStart.value = el.scrollLeft <= 1
  atEnd.value = el.scrollLeft + el.clientWidth >= el.scrollWidth - 1
}

function page(direction: 1 | -1) {
  const el = rail.value
  if (!el) return
  const smooth = !window.matchMedia('(prefers-reduced-motion: reduce)').matches
  el.scrollBy({ left: direction * el.clientWidth, behavior: smooth ? 'smooth' : 'auto' })
}

function onWheel(e: WheelEvent) {
  const el = rail.value
  if (!el || !overflowing.value || Math.abs(e.deltaY) <= Math.abs(e.deltaX)) return
  if ((e.deltaY > 0 && atEnd.value) || (e.deltaY < 0 && atStart.value)) return
  e.preventDefault()
  el.scrollLeft += e.deltaY
}

watch(current, async () => {
  await nextTick()
  if (rail.value) rail.value.scrollLeft = 0
  measure()
})
onMounted(() => {
  measure()
  window.addEventListener('resize', measure)
})
onBeforeUnmount(() => window.removeEventListener('resize', measure))
const tabbed = groups.length > 1
const tablist = ref<HTMLElement | null>(null)

function onTabKey(e: KeyboardEvent) {
  const last = groups.length - 1
  const moves: Record<string, number> = {
    ArrowRight: active.value === last ? 0 : active.value + 1,
    ArrowLeft: active.value === 0 ? last : active.value - 1,
    Home: 0,
    End: last,
  }
  const next = moves[e.key]
  if (next === undefined) return
  e.preventDefault()
  active.value = next
  ;(tablist.value?.children[next] as HTMLElement | undefined)?.focus()
}
</script>

<template>
  <section class="shelf" aria-label="网站" :style="{ '--cols': columns }">
    <div class="head">
      <div v-if="tabbed" ref="tablist" class="tabs" role="tablist" aria-label="网站分组" @keydown="onTabKey">
        <button
          v-for="(g, i) in groups"
          :id="`tab-${i}`"
          :key="g.name"
          type="button"
          role="tab"
          :aria-selected="active === i"
          :tabindex="active === i ? 0 : -1"
          aria-controls="link-panel"
          :class="{ on: active === i }"
          @click="active = i"
        >
          {{ g.name }}
        </button>
      </div>
      <slot name="aside" />
    </div>

    <div
      id="link-panel"
      class="panes"
      :role="tabbed ? 'tabpanel' : undefined"
      :aria-labelledby="tabbed ? `tab-${active}` : undefined"
    >
      <button
        v-if="overflowing"
        class="nav prev"
        type="button"
        aria-label="往前看"
        tabindex="-1"
        :disabled="atStart"
        @click="page(-1)"
      >
        <PhCaretLeft aria-hidden="true" />
      </button>
      <Transition name="swap" mode="out-in" @after-enter="measure">
        <ul
          v-if="current"
          :key="current.name"
          ref="rail"
          class="grid"
          :class="{ rail: overflowing, 'at-start': atStart, 'at-end': atEnd }"
          @scroll.passive="measure"
          @wheel="onWheel"
        >
          <li v-for="(link, i) in current.links" :key="link.url" :style="{ '--i': i }">
            <a class="item" :href="link.url" target="_blank" rel="noopener noreferrer">
              <span class="bubble">
                <component :is="link.icon" class="icon" aria-hidden="true" />
              </span>
              <span class="name">{{ link.name }}</span>
            </a>
          </li>
        </ul>
      </Transition>
      <button
        v-if="overflowing"
        class="nav next"
        type="button"
        aria-label="往后看"
        tabindex="-1"
        :disabled="atEnd"
        @click="page(1)"
      >
        <PhCaretRight aria-hidden="true" />
      </button>
    </div>
  </section>
</template>

<style scoped>
.shelf {
  --col: clamp(40px, 12.6vw, 4.5rem);
  --gap: clamp(6px, 2.4vw, 1.8rem);
  width: calc(var(--cols) * var(--col) + (var(--cols) - 1) * var(--gap));
  max-width: 100%;
  display: flex;
  flex-direction: column;
  gap: 26px;
}

.head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
}

.tabs {
  flex: none;
  display: flex;
  gap: 4px;
  padding: 5px;
  border-radius: 999px;
  background: var(--veil);
}

:root[data-scene='photo'] .tabs,
:root[data-scene='photo'] .bubble {
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

.tabs button {
  padding: 6px 18px;
  border-radius: 999px;
  font-size: 0.86rem;
  color: var(--ink-soft);
  text-shadow: var(--text-shadow);
  transition:
    background-color 0.35s var(--ease),
    color 0.35s var(--ease),
    box-shadow 0.35s var(--ease);
}

.tabs button:hover {
  color: var(--ink);
}

.tabs button.on {
  color: var(--ink);
  text-shadow: none;
  background: var(--veil-strong);
  box-shadow: var(--glow);
}

.panes {
  position: relative;
}

.grid {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(var(--cols), var(--col));
  gap: var(--gap);
}

.grid.rail {
  --fade: 3rem;
  grid-template-columns: none;
  grid-auto-flow: column;
  grid-auto-columns: var(--col);
  overflow-x: auto;
  overscroll-behavior-x: contain;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
  padding: 14px 0 40px;
  margin: -14px 0 -40px;
  mask-image: linear-gradient(to right, transparent, #000 var(--fade), #000 calc(100% - var(--fade)), transparent);
}

.grid.rail::-webkit-scrollbar {
  display: none;
}

.grid.rail.at-start {
  mask-image: linear-gradient(to right, #000 calc(100% - var(--fade)), transparent);
}

.grid.rail.at-end {
  mask-image: linear-gradient(to right, transparent, #000 var(--fade));
}

.grid.rail.at-start.at-end {
  mask-image: none;
}

.grid.rail li {
  scroll-snap-align: start;
}

.nav {
  position: absolute;
  top: calc(clamp(38px, 11vw, 3.9rem) / 2);
  translate: 0 -50%;
  display: grid;
  place-items: center;
  width: 1.9rem;
  height: 1.9rem;
  border-radius: 50%;
  color: var(--ink-soft);
  background: var(--veil);
  transition:
    opacity 0.3s var(--ease),
    color 0.3s var(--ease),
    background-color 0.3s var(--ease);
}

.nav svg {
  width: 0.85rem;
  height: 0.85rem;
}

.nav:hover {
  color: var(--ink);
  background: var(--veil-strong);
}

.nav:disabled {
  opacity: 0;
  pointer-events: none;
}

.prev {
  right: calc(100% + 0.8rem);
}

.next {
  left: calc(100% + 0.8rem);
}

@media (hover: none), (max-width: 900px) {
  .nav {
    display: none;
  }
}

.grid li {
  animation: rise 0.6s var(--ease) both;
  animation-delay: calc(var(--i) * 0.045s);
}

@keyframes rise {
  from {
    opacity: 0;
    filter: blur(4px);
  }
}

.item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: clamp(6px, 1.6vw, 10px);
  width: var(--col);
  border-radius: 20px;
}

.bubble {
  display: grid;
  place-items: center;
  width: clamp(38px, 11vw, 3.9rem);
  height: clamp(38px, 11vw, 3.9rem);
  border-radius: 50%;
  background: var(--veil);
  transition:
    transform 0.45s var(--ease),
    background-color 0.45s var(--ease),
    box-shadow 0.45s var(--ease);
}

.icon {
  width: clamp(18px, 5vw, 1.6rem);
  height: clamp(18px, 5vw, 1.6rem);
  color: var(--ink);
  opacity: 0.82;
  transition:
    opacity 0.45s var(--ease),
    color 0.45s var(--ease);
  overflow: visible;
}

.name {
  font-size: clamp(0.68rem, 2.9vw, 0.82rem);
  color: var(--ink);
  text-shadow: var(--text-shadow);
  white-space: nowrap;
  transition: color 0.45s var(--ease);
}

.item:hover .bubble,
.item:focus-visible .bubble {
  transform: translateY(-4px);
  background: var(--veil-strong);
  box-shadow: var(--glow);
}

.item:hover .icon,
.item:focus-visible .icon {
  opacity: 1;
  color: var(--accent);
}

.item:focus-visible {
  box-shadow: none;
}

.item:focus-visible .bubble {
  box-shadow: var(--ring);
}

.item:active .bubble {
  transform: scale(0.95);
}

.swap-enter-active,
.swap-leave-active {
  transition:
    opacity 0.3s var(--ease),
    filter 0.3s var(--ease);
}

.swap-enter-from,
.swap-leave-to {
  opacity: 0;
  filter: blur(6px);
}

@media (max-width: 900px) {
  .shelf {
    align-self: center;
  }

  .head {
    flex-direction: column-reverse;
    gap: 22px;
  }

  .grid:not(.rail) {
    grid-template-columns: repeat(auto-fit, var(--col));
    justify-content: center;
  }
}
</style>
