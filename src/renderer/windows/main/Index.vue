<script setup lang="ts">
import { onMounted, ref } from "vue";
import TitleBar from "../../components/TitleBar.vue";
import YTMViewLoading from "../../components/YTMViewLoading.vue";

const keyboardFocus = ref<HTMLElement>(null);
const keyboardFocusZero = ref<HTMLElement>(null);

onMounted(() => {
  window.onfocus = () => {
    if (document.activeElement != keyboardFocusZero.value) {
      keyboardFocusZero.value.focus();
      keyboardFocusZero.value.blur();
    }
  };
  keyboardFocus.value.onfocus = () => window.ytmd.switchFocus("ytm");
  window.ytmd.requestWindowState();
});
</script>

<template>
  <div ref="keyboardFocusZero" tabindex="0"></div>
  <Suspense>
    <TitleBar is-main-window has-home-button has-settings-button has-minimize-button has-maximize-button title="Sozless" />
  </Suspense>
  <Suspense><YTMViewLoading /></Suspense>
  <div ref="keyboardFocus" tabindex="32767"></div>
</template>
