<template>
  <v-overlay
    :model-value="loading"
    persistent
    content-class="text-center"
    class="align-center justify-center"
  >
    <v-progress-circular
      indeterminate
      size="64"
    />
    <br>
    {{ $t('loading') }}
  </v-overlay>
  <Message />
  <router-view />
</template>

<script lang="ts" setup>
import Message from '@/components/message.vue'
import { inject, ref, Ref } from 'vue'

const loading:Ref = inject('loading')?? ref(false)

// Change page title
document.title = "S-UI " + document.location.hostname
</script>

<style>
/* No blanket `direction: ltr` on inputs/list items: it forced every field
   (Persian names, remarks, groups included) left-aligned with the caret on
   the wrong side in RTL. Fields holding code/URLs set dir="ltr" themselves;
   everything else follows the page direction set in locales/index.ts. */
</style>