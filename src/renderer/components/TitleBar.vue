<script setup lang="ts">
import { onBeforeMount, ref } from "vue";

const props = defineProps({
  title: { type: String, default: null },
  icon: { type: String, default: null },
  iconFile: { type: String, default: null },
  hasHomeButton: Boolean,
  hasSettingsButton: Boolean,
  hasMinimizeButton: Boolean,
  hasMaximizeButton: Boolean,
  centerTitleText: Boolean,
  isMainWindow: { type: Boolean, default: false }
});

const minimizeWindow = window.ytmd.minimizeWindow;
const maximizeWindow = window.ytmd.maximizeWindow;
const restoreWindow = window.ytmd.restoreWindow;
const closeWindow = window.ytmd.closeWindow;
const openSettingsWindow = window.ytmd.openSettingsWindow;
const navigateToDefault = window.ytmd.ytmViewNavigateDefault;

const wcoVisible = ref(window.navigator.windowControlsOverlay.visible);
const windowMaximized = ref(false);
const windowFullscreen = ref(false);

window.ytmd.handleWindowEvents((event, state) => {
  windowMaximized.value = state.maximized;
  windowFullscreen.value = state.fullscreen;
});
window.navigator.windowControlsOverlay.addEventListener("geometrychange", event => { wcoVisible.value = event.visible; });

const ytmViewUnresponsive = ref(false);
const appUpdateDownloaded = ref(false);

if (props.isMainWindow) {
  const memoryStore = window.ytmd.memoryStore;
  onBeforeMount(async () => {
    ytmViewUnresponsive.value = (await memoryStore.get("ytmViewUnresponsive")) ?? false;
    appUpdateDownloaded.value = (await memoryStore.get("appUpdateDownloaded")) ?? false;
  });
  memoryStore.onStateChanged(newState => {
    ytmViewUnresponsive.value = newState.ytmViewUnresponsive;
    appUpdateDownloaded.value = newState.appUpdateDownloaded;
  });
}
</script>

<template>
  <header v-if="!windowFullscreen" class="titlebar">
    <div class="brand-area">
      <div class="brand-mark" aria-hidden="true"><span class="material-symbols-outlined">music_note</span></div>
      <span class="brand-name">{{ title || "Sozless" }}</span>
      <span v-if="ytmViewUnresponsive" class="status-badge">Нет ответа</span>
    </div>

    <div class="service-chip" aria-label="Источник музыки — YouTube Music">
      <span class="material-symbols-outlined">graphic_eq</span><span>YouTube Music</span>
    </div>

    <div class="right-area">
      <button v-if="appUpdateDownloaded" class="chrome-button update-button" title="Обновление готово" aria-label="Перезапустить для обновления" @click="window.ytmd.restartApplicationForUpdate()">
        <span class="material-symbols-outlined">upgrade</span>
      </button>
      <div class="app-buttons">
        <slot name="app-buttons"></slot>
        <button v-if="hasHomeButton" class="chrome-button" title="Главная" aria-label="Открыть главную" @click="navigateToDefault"><span class="material-symbols-outlined">home</span></button>
        <button v-if="hasSettingsButton" class="chrome-button" title="Настройки" aria-label="Открыть настройки" @click="openSettingsWindow"><span class="material-symbols-outlined">settings</span></button>
      </div>
      <div v-if="!wcoVisible" class="window-buttons">
        <button v-if="hasMinimizeButton" class="window-button" aria-label="Свернуть" @click="minimizeWindow"><span class="material-symbols-outlined">remove</span></button>
        <button v-if="hasMaximizeButton && !windowMaximized" class="window-button" aria-label="Развернуть" @click="maximizeWindow"><span class="material-symbols-outlined small-symbol">crop_square</span></button>
        <button v-if="hasMaximizeButton && windowMaximized" class="window-button" aria-label="Восстановить" @click="restoreWindow"><span class="material-symbols-outlined small-symbol">filter_none</span></button>
        <button class="window-button close-button" aria-label="Закрыть" @click="closeWindow"><span class="material-symbols-outlined">close</span></button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.titlebar { position:relative; left:env(titlebar-area-x,0); width:env(titlebar-area-width,100%); height:36px; display:grid; grid-template-columns:minmax(180px,1fr) auto minmax(180px,1fr); align-items:center; padding-left:10px; color:var(--sozless-text); background:var(--sozless-chrome); border-bottom:1px solid var(--sozless-border); user-select:none; -webkit-app-region:drag; }
.brand-area,.right-area,.app-buttons,.window-buttons { display:flex; align-items:center; }
.brand-area { min-width:0; gap:8px; }
.brand-mark { width:18px; height:18px; flex:0 0 18px; display:grid; place-items:center; border-radius:5px; color:#fff; background:linear-gradient(145deg,#ff6380,var(--sozless-accent)); box-shadow:0 4px 12px rgba(255,55,95,.24); }
.brand-mark .material-symbols-outlined { font-size:13px; font-variation-settings:"FILL" 1,"wght" 600,"GRAD" 0,"opsz" 20; }
.brand-name { overflow:hidden; color:rgba(255,255,255,.92); font-size:12px; font-weight:650; text-overflow:ellipsis; white-space:nowrap; }
.status-badge { padding:2px 6px; border:1px solid rgba(255,91,115,.28); border-radius:5px; color:#ff8da0; background:var(--sozless-accent-soft); font-size:10px; }
.service-chip { height:26px; display:flex; align-items:center; gap:6px; padding:0 13px; border:1px solid var(--sozless-border); border-radius:8px; color:var(--sozless-muted); background:var(--sozless-raised); font-size:11px; }
.service-chip .material-symbols-outlined { font-size:14px; color:rgba(255,255,255,.78); }
.right-area { justify-self:end; height:36px; }
.app-buttons { gap:2px; margin-right:8px; }
.chrome-button,.window-button { display:grid; place-items:center; border:0; color:var(--sozless-muted); background:transparent; cursor:default; -webkit-app-region:no-drag; }
.chrome-button { width:28px; height:28px; border-radius:7px; }
.chrome-button:hover { color:var(--sozless-text); background:var(--sozless-raised-hover); }
.chrome-button .material-symbols-outlined { font-size:17px; font-variation-settings:"FILL" 0,"wght" 350,"GRAD" 0,"opsz" 20; }
.update-button { color:#ff6b84; background:var(--sozless-accent-soft); margin-right:4px; }
.window-buttons { height:36px; }
.window-button { width:40px; height:36px; }
.window-button:hover { color:var(--sozless-text); background:rgba(255,255,255,.08); }
.window-button .material-symbols-outlined { font-size:18px; font-variation-settings:"FILL" 0,"wght" 250,"GRAD" 0,"opsz" 20; }
.window-button .small-symbol { font-size:15px; }
.close-button:hover { color:#fff; background:#c42b3a; }
@media (max-width:720px) { .titlebar { grid-template-columns:minmax(96px,1fr) auto; } .service-chip { display:none; } }
</style>
