<template>
  <div class="forum-page-loader">
    <div v-if="error" class="row items-center justify-center gap-8">
      <span role="alert" class="text-negative">{{ error }}</span>
      <q-btn flat no-caps color="primary" label="重试加载更多" @click="emit('load')" />
    </div>
    <div v-else-if="loading" role="status" class="row items-center justify-center gap-8">
      <q-spinner color="primary" aria-hidden="true" />
      <span>正在加载…</span>
    </div>
    <q-btn v-else-if="!isSupported" flat no-caps color="primary" label="加载更多" @click="emit('load')" />
    <div v-else ref="sentinel" class="forum-page-loader__sentinel" aria-hidden="true"></div>
  </div>
</template>

<script setup lang="ts">
import { useIntersectionObserver } from '@vueuse/core'
import { ref } from 'vue'

const props = defineProps<{ loading: boolean; error: string }>()
const emit = defineEmits<{ load: [] }>()
const sentinel = ref<HTMLElement | null>(null)

const { isSupported } = useIntersectionObserver(
  sentinel,
  (entries) => {
    if (
      !props.loading &&
      !props.error &&
      entries.some((entry) => entry.target === sentinel.value && entry.isIntersecting)
    ) {
      emit('load')
    }
  },
  { rootMargin: '0px 0px 160px 0px' },
)
</script>

<style scoped>
.forum-page-loader {
  text-align: center;
}

.forum-page-loader__sentinel {
  min-width: 1px;
  height: 1px;
}
</style>
