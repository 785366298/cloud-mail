<template>
  <div class="container">
    <emailScroll ref="emailScrollRef" :getEmailList="getEmailList" :type="'all'" :jumpContent="jumpContent" />
  </div>
</template>

<script setup>
import emailScroll from '@/components/email-scroll/index.vue'
import { allEmailList } from '@/request/all-email.js'
import { useRouter } from 'vue-router'

defineOptions({
  name: 'recent-email'
})

const router = useRouter()

function formatUtc(date) {
  return date.toISOString().slice(0, 19).replace('T', ' ')
}

async function getEmailList(emailId, size) {
  const now = new Date()
  const start = new Date(now.getTime() - 60 * 60 * 1000)
  return allEmailList({
    emailId,
    size,
    type: 'all',
    startTime: formatUtc(start),
    endTime: formatUtc(now)
  })
}

function jumpContent(email) {
  router.push({ name: 'content', params: { emailId: email.emailId, mailbox: 'recent-email' } })
}
</script>

<style scoped lang="scss">
.container {
  height: 100%;
}
</style>
