<template>
  <Notivue v-slot="item">
    <NotivueSwipe :item="item">
      <Notification
        :item="item"
        :theme="theme"
        :dir="direction"
        :icons="outlinedIcons"
        :hide-close="true"
        @click="item.clear"
      />
    </NotivueSwipe>
  </Notivue>
</template>

<script lang="ts" setup>
import { Notivue, Notification, NotivueSwipe, outlinedIcons, pastelTheme, darkTheme } from 'notivue'
import { computed } from 'vue'
import { useTheme } from 'vuetify'
import vuetify from '@/plugins/vuetify'

const Theme = useTheme()

const theme = computed(() =>{
  // The default theme is the 'system' pseudo-theme, whose name stays
  // "system" even on a light OS: branch on the resolved darkness instead.
  let currenTheme = Theme.current.value.dark ? darkTheme : pastelTheme
  currenTheme = {
    ...currenTheme,
    '--nv-width': 'min(420px, calc(100dvw - 32px))',
  }
  return currenTheme
})

const direction = computed(() => {
  return vuetify.locale.isRtl ? 'rtl' : 'ltr'
})
</script>

<style>
:root {
  --nv-z: 10020;
}

</style>