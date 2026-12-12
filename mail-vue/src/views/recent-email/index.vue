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

/* email.create_time 由 SQLite CURRENT_TIMESTAMP 以 UTC 'YYYY-MM-DD HH:mm:ss' 存储，后端 /allEmail/list 按 startDate/endDate 与之做字符串比较，故这里必须传同格式 UTC 时间。 */ function formatUtc(date) {
  return date.toISOString().slice(0, 19).replace('T', ' ')
}

async function getEmailList(emailId, size) {
  const now = new Date()
  const start = new Date(now.getTime() - 60 * 60 * 1000)
  return allEmailList({
    emailId,
    size,
    type: 'all',
    startDate: formatUtc(start),
    endDate: formatUtc(now)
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
