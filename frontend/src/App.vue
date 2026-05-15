<template>
  <div class="chat-container">
    <!-- 头部 -->
    <div class="chat-header">
      <div class="avatar">🤖</div>
      <div class="title">
        <h1>智能客服</h1>
        <span class="status" :class="{ online: isConnected }">
          {{ isConnected ? '在线' : '连接中...' }}
        </span>
      </div>
      <button class="history-btn" @click="toggleHistory" title="对话历史">
        📜
      </button>

      <!-- 用户切换 -->
      <div class="user-switcher">
        <button class="user-btn" @click="showUserMenu = !showUserMenu">
          <span class="user-avatar">👤</span>
          <span class="user-name">{{ currentUserName }}</span>
          <span class="dropdown-arrow">▼</span>
        </button>
        <div v-if="showUserMenu" class="user-menu">
          <div
            v-for="user in userList"
            :key="user.id"
            class="user-menu-item"
            :class="{ active: userId === user.id }"
            @click="switchUser(user)"
          >
            <span class="user-avatar-small">👤</span>
            {{ user.username }}
          </div>
        </div>
      </div>
    </div>

    <!-- 历史记录侧边栏 -->
    <div class="history-sidebar" :class="{ open: showHistory }">
      <div class="history-header">
        <h3>对话历史</h3>
        <button class="close-btn" @click="showHistory = false">✕</button>
      </div>
      <div class="history-list">
        <div
          v-for="item in conversationHistory"
          :key="item.session_id"
          class="history-item"
          :class="{ active: sessionId === item.session_id }"
        >
          <div class="history-content" @click="loadHistory(item)">
            <div class="history-title">{{ item.title || '新对话' }}</div>
            <div class="history-time">{{ formatDate(item.updated_at) }}</div>
          </div>
          <button class="delete-btn" @click.stop="deleteHistory(item.session_id)" title="删除">🗑️</button>
        </div>
        <div v-if="conversationHistory.length === 0" class="history-empty">
          暂无历史记录
        </div>
      </div>
    </div>
    <div v-if="showHistory" class="history-overlay" @click="showHistory = false"></div>

    <!-- 消息区域 -->
    <div class="chat-messages" ref="messagesContainer">
      <div
        v-for="(msg, index) in messages"
        :key="index"
        class="message"
        :class="msg.type"
      >
        <div class="avatar">{{ msg.type === 'user' ? '🌙' : '🤖' }}</div>
        <div class="content">
          <div class="bubble markdown-body" v-html="renderMarkdown(msg.content)"></div>
          <!-- 推荐问题 -->
          <div v-if="msg.recommendations && msg.recommendations.length" class="recommendations">
            <span class="rec-label">你可能还想问：</span>
            <button
              v-for="(q, ri) in msg.recommendations"
              :key="ri"
              class="rec-btn"
              @click="askRecommendation(q)"
            >{{ q }}</button>
          </div>
          <div class="time">{{ msg.time }}</div>
        </div>
      </div>

      <!-- 加载中提示 -->
      <div v-if="isLoading && !hitlPending" class="message bot">
        <div class="avatar">🤖</div>
        <div class="content">
          <div class="bubble loading">
            <span class="dot"></span>
            <span class="dot"></span>
            <span class="dot"></span>
          </div>
        </div>
      </div>
    </div>

    <!-- ========== HITL 确认弹窗 ========== -->
    <div v-if="hitlPending" class="hitl-overlay">
      <div class="hitl-dialog">
        <div class="hitl-icon">⚠️</div>
        <h3 class="hitl-title">需要您确认以下操作</h3>
        <div class="hitl-items">
          <div
            v-for="(item, idx) in hitlConfirmations"
            :key="idx"
            class="hitl-item"
          >
            <div class="hitl-item-msg">{{ item.message }}</div>
            <div class="hitl-item-actions">
              <button
                class="hitl-btn hitl-btn-confirm"
                @click="handleHitlConfirm(item, true)"
                :disabled="hitlConfirming"
              >
                ✅ 确认执行
              </button>
              <button
                class="hitl-btn hitl-btn-reject"
                @click="handleHitlConfirm(item, false)"
                :disabled="hitlConfirming"
              >
                ❌ 拒绝
              </button>
            </div>
          </div>
        </div>
        <div v-if="hitlConfirming" class="hitl-loading">正在处理确认...</div>
      </div>
    </div>

    <!-- 输入区域 -->
    <div class="chat-input">
      <input
        v-model="inputMessage"
        type="text"
        placeholder="请输入您的问题..."
        @keyup.enter="sendMessage"
        :disabled="isLoading || hitlPending"
      />
      <button v-if="isGenerating" @click="stopGeneration" class="stop-btn">
        停止
      </button>
      <button v-else @click="sendMessage" :disabled="isLoading || !inputMessage.trim() || hitlPending">
        发送
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'
import axios from 'axios'
import { marked } from 'marked'
import DOMPurify from 'dompurify'

// 配置 marked
marked.setOptions({
  breaks: true,
  gfm: true
})

// 渲染 Markdown 内容
function renderMarkdown(content) {
  const html = marked.parse(content)
  return DOMPurify.sanitize(html)
}

// 消息列表
const messages = ref([
  {
    type: 'bot',
    content: '您好！我是小元，专注于为制造业企业提供专业咨询服务的智能客服。我可以帮助您解答关于生产管理、设备维护、质量控制、供应链管理等方面的问题。请问有什么可以帮您的吗？',
    time: formatTime(new Date())
  }
])

// 输入框内容
const inputMessage = ref('')

// 加载状态
const isLoading = ref(false)

// 停止生成状态（保留兼容，非流式模式下不使用）
const isGenerating = ref(false)

// AbortController 用于取消请求
let abortController = null

// 连接状态
const isConnected = ref(false)

// 用户ID
const userId = ref(1)

// 用户列表
const userList = ref([])

// 用户菜单显示状态
const showUserMenu = ref(false)

// 当前用户名
const currentUserName = ref('用户1')

// 会话ID
const sessionId = ref(null)

// 从 localStorage 恢复 sessionId
const savedSessionId = localStorage.getItem('chat_session_id')
const savedUserId = localStorage.getItem('chat_user_id')
if (savedSessionId) {
  sessionId.value = savedSessionId
}

// 监听 sessionId 变化，保存到 localStorage
function saveSessionToStorage() {
  if (sessionId.value) {
    localStorage.setItem('chat_session_id', sessionId.value)
    localStorage.setItem('chat_user_id', userId.value)
  } else {
    localStorage.removeItem('chat_session_id')
  }
}

// ==================== HITL 相关状态 ====================

/** 是否有待确认的操作（弹窗显示控制） */
const hitlPending = ref(false)

/** 待确认的列表（从 /api/chat 返回的 pending_confirmations） */
const hitlConfirmations = ref([])

/** 当前关联的 run_id（用于 /confirm 接口） */
const hitlRunId = ref(null)

/** 当前关联的 session_id */
const hitlSessionId = ref(null)

/** 正在提交确认中 */
const hitlConfirming = ref(false)

/** 当前 bot 消息索引（用于更新消息内容） */
let currentBotIndex = -1

// ==================== 历史记录相关 ====================

const showHistory = ref(false)
const conversationHistory = ref([])

async function loadUserList() {
  try {
    const response = await axios.get('/api/users')
    if (response.data.success) {
      userList.value = response.data.users
      const currentUser = userList.value.find(u => u.id === userId.value)
      if (currentUser) {
        currentUserName.value = currentUser.username
      }
    }
  } catch (error) {
    console.error('加载用户列表失败:', error)
  }
}

async function switchUser(user) {
  userId.value = user.id
  currentUserName.value = user.username
  showUserMenu.value = false
  // 清空当前对话和 HITL 状态
  resetHitl()
  messages.value = [{
    type: 'bot',
    content: `已切换到 ${user.username}，开始新的对话吧！`,
    time: formatTime(new Date())
  }]
  sessionId.value = null
  localStorage.removeItem('chat_session_id')
  await loadHistoryList()
}

async function loadHistoryList() {
  try {
    const response = await axios.get(`/api/history?user_id=${userId.value}`)
    if (response.data.success) {
      conversationHistory.value = response.data.sessions
    }
  } catch (error) {
    console.error('加载历史记录失败:', error)
  }
}

async function loadHistory(item) {
  try {
    const response = await axios.get(`/api/history/${item.session_id}?user_id=${userId.value}`)
    if (response.data.success) {
      messages.value = response.data.messages.map(msg => ({
        type: msg.role === 'user' ? 'user' : 'bot',
        content: msg.content,
        time: ''
      }))
      sessionId.value = item.session_id
      saveSessionToStorage()
      showHistory.value = false
      resetHitl()
      nextTick(() => scrollToBottom())
    }
  } catch (error) {
    console.error('加载对话失败:', error)
  }
}

async function deleteHistory(delSessionId) {
  if (!confirm('确定要删除这条对话记录吗？')) return
  try {
    await axios.delete(`/api/history/${delSessionId}`)
    await loadHistoryList()
    if (delSessionId === sessionId.value) {
      resetHitl()
      messages.value = [{
        type: 'bot',
        content: '您好！我是小元，专注于为制造业企业提供专业咨询服务的智能客服。我可以帮助您解答关于生产管理、设备维护、质量控制、供应链管理等方面的问题。请问有什么可以帮您的吗？',
        time: formatTime(new Date())
      }]
      sessionId.value = null
      localStorage.removeItem('chat_session_id')
    }
  } catch (error) {
    console.error('删除失败:', error)
  }
}

function toggleHistory() {
  showHistory.value = !showHistory.value
  if (showHistory.value) {
    loadHistoryList()
  }
}

// 格式化日期
function formatDate(dateStr) {
  if (!dateStr) return ''
  const date = new Date(dateStr)
  const now = new Date()
  const diff = now - date
  const day = 24 * 60 * 60 * 1000

  if (diff < day && date.getDate() === now.getDate()) {
    return '今天 ' + formatTime(date)
  } else if (diff < 2 * day) {
    return '昨天 ' + formatTime(date)
  } else {
    return date.toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' }) + ' ' + formatTime(date)
  }
}

// 消息容器引用
const messagesContainer = ref(null)

function formatTime(date) {
  return date.toLocaleTimeString('zh-CN', {
    hour: '2-digit',
    minute: '2-digit'
  })
}

function scrollToBottom() {
  nextTick(() => {
    if (messagesContainer.value) {
      messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
    }
  })
}

// 重置 HITL 状态
function resetHitl() {
  hitlPending.value = false
  hitlConfirmations.value = []
  hitlRunId.value = null
  hitlSessionId.value = null
  hitlConfirming.value = false
  currentBotIndex = -1
}

// ==================== 发送消息 — 使用流式 /api/chat/stream（支持 HITL） ====================

async function sendMessage() {
  const message = inputMessage.value.trim()
  if (!message || isLoading.value || hitlPending.value) return

  // 添加用户消息
  messages.value.push({
    type: 'user',
    content: message,
    time: formatTime(new Date())
  })

  // 清空输入框
  inputMessage.value = ''

  // 滚动到底部
  scrollToBottom()

  // 设置加载状态
  isLoading.value = true
  isGenerating.value = true

  // 添加一个空的机器人消息占位
  const botMessage = {
    type: 'bot',
    content: '',
    time: formatTime(new Date()),
    recommendations: []
  }
  messages.value.push(botMessage)
  currentBotIndex = messages.value.length - 1

  try {
    // 调用流式接口 /api/chat/stream（支持打字机效果 + HITL）
    const response = await fetch('/api/chat/stream', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        user_id: userId.value,
        message: message,
        session_id: sessionId.value
      })
    })

    if (!response.ok) throw new Error(`HTTP ${response.status}`)

    const reader = response.body.getReader()
    const decoder = new TextDecoder()
    let buffer = ''

    while (true) {
      const { done, value } = await reader.read()
      if (done) break

      buffer += decoder.decode(value, { stream: true })
      const lines = buffer.split('\n')
      buffer = lines.pop() || ''  // 保留未完成的行

      for (const line of lines) {
        if (!line.startsWith('data: ') || line === 'data: [DONE]') continue

        try {
          const chunk = JSON.parse(line.slice(6))

          // 保存会话ID
          if (chunk.session_id) {
            sessionId.value = chunk.session_id
            saveSessionToStorage()
          }

          if (chunk.is_final) {
            // ========== 最终消息 ==========
            if (chunk.hitl_required) {
              // ====== HITL 模式：有待确认的操作 ======
              hitlConfirmations.value = chunk.pending_confirmations || []
              hitlRunId.value = chunk.run_id
              hitlSessionId.value = sessionId.value
              hitlPending.value = true
              // 保持 isLoading=true，禁用输入框
            } else {
              // ====== 正常完成 ======
              if (chunk.recommendations) {
                messages.value[currentBotIndex].recommendations = chunk.recommendations
              }
              isLoading.value = false
              isGenerating.value = false
            }
          } else {
            // ========== 流式文本 chunk（打字机效果） ==========
            if (chunk.content) {
              messages.value[currentBotIndex].content += chunk.content
              scrollToBottom()
            }
          }
        } catch (e) {
          console.warn('SSE 解析失败:', e)
        }
      }
    }

    scrollToBottom()

  } catch (error) {
    console.error('发送消息失败:', error)
    messages.value[currentBotIndex].content = '抱歉，服务暂时不可用，请稍后再试。'
    isLoading.value = false
    isGenerating.value = false
    scrollToBottom()
  }
}

// ==================== HITL 确认处理 ====================

/**
 * 处理单个确认项的选择（确认或拒绝）
 * 当所有项都选择后，自动调用 /api/chat/confirm 接口
 */
async function handleHitlConfirm(item, confirmed) {
  // 更新该项的确认状态
  item.userChoice = confirmed

  // 检查是否所有项都已做出选择
  const allDecided = hitlConfirmations.value.every(i => i.userChoice !== undefined)
  if (!allDecided) return

  // 所有项都已决定，提交确认
  hitlConfirming.value = true

  try {
    const confirmPayload = {
      user_id: userId.value,
      session_id: hitlSessionId.value,
      run_id: hitlRunId.value,
      confirmations: hitlConfirmations.value.map(c => ({
        requirement_id: c.requirement_id,
        confirmed: c.userChoice
      }))
    }

    const response = await axios.post('/api/chat/confirm', confirmPayload)
    const data = response.data

    // 更新 bot 消息为最终结果
    if (currentBotIndex >= 0 && currentBotIndex < messages.value.length) {
      if (data.success) {
        messages.value[currentBotIndex].content = data.message || '操作已完成'
        if (data.recommendations && data.recommendations.length > 0) {
          messages.value[currentBotIndex].recommendations = data.recommendations
        }
      } else {
        messages.value[currentBotIndex].content = data.message || '确认处理失败'
      }
    }

    resetHitl()
    isLoading.value = false
    isGenerating.value = false
    scrollToBottom()

  } catch (error) {
    console.error('HITL 确认失败:', error)
    if (currentBotIndex >= 0 && currentBotIndex < messages.value.length) {
      messages.value[currentBotIndex].content = '确认处理失败，请重试'
    }
    hitlConfirming.value = false
  }
}

// 停止生成（兼容旧逻辑）
function stopGeneration() {
  if (abortController) {
    abortController.abort()
    isGenerating.value = false
  }
}

// 点击推荐问题
function askRecommendation(question) {
  inputMessage.value = question
  sendMessage()
}

// 检查服务状态
async function checkHealth() {
  try {
    await axios.get('/health')
    isConnected.value = true
  } catch {
    isConnected.value = false
  }
}

// 组件挂载
onMounted(async () => {
  checkHealth()
  loadUserList()

  if (savedSessionId && savedUserId && parseInt(savedUserId) === userId.value) {
    await loadHistoryBySessionId(savedSessionId)
  }

  setInterval(checkHealth, 10000)
})

// 根据 sessionId 加载历史消息
async function loadHistoryBySessionId(sessionIdParam) {
  try {
    const response = await axios.get(`/api/history/${sessionIdParam}?user_id=${userId.value}`)
    if (response.data.success && response.data.messages.length > 0) {
      messages.value = response.data.messages.map(msg => ({
        type: msg.role === 'user' ? 'user' : 'bot',
        content: msg.content,
        time: ''
      }))
      sessionId.value = sessionIdParam
      nextTick(() => scrollToBottom())
    }
  } catch (error) {
    console.error('加载历史对话失败:', error)
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.chat-container {
  width: 800px;
  min-width: 800px;
  height: 90vh;
  background: #f8fafc;
  border-radius: 20px;
  box-shadow: 0 25px 80px rgba(0, 0, 0, 0.4);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.1);
  position: relative; /* 用于 HITL overlay 定位 */
}

/* 头部样式 */
.chat-header {
  position: relative;
  background: linear-gradient(135deg, #0ea5e9 0%, #06b6d4 100%);
  color: white;
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 15px;
}

.chat-header .avatar {
  font-size: 40px;
}

.chat-header .title {
  flex: 1;
  min-width: 0;
}

.chat-header .title h1 {
  font-size: 20px;
  font-weight: 600;
}

.chat-header .status {
  font-size: 12px;
  opacity: 0.8;
}

.chat-header .status.online {
  color: #90EE90;
}

/* 历史记录按钮 */
.chat-header .history-btn {
  position: absolute;
  right: 20px;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255, 255, 255, 0.2);
  border: none;
  width: 40px;
  height: 40px;
  font-size: 18px;
  border-radius: 50%;
  cursor: pointer;
  transition: background 0.2s;
  padding: 0;
}

.chat-header .history-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* 用户切换器 */
.user-switcher {
  position: relative;
  margin-left: auto;
  margin-right: 60px;
}

.user-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  background: rgba(255, 255, 255, 0.2);
  border: none;
  padding: 8px 12px;
  border-radius: 20px;
  color: white;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.2s;
  max-width: 120px;
}

.user-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

.user-avatar {
  font-size: 16px;
}

.user-name {
  max-width: 80px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.dropdown-arrow {
  font-size: 10px;
  opacity: 0.8;
}

.user-menu {
  position: absolute;
  top: 100%;
  right: 0;
  margin-top: 8px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  min-width: 150px;
  overflow: hidden;
  z-index: 1001;
}

.user-menu-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 14px;
  color: #333;
  cursor: pointer;
  transition: background 0.2s;
}

.user-menu-item:hover {
  background: #f5f5f5;
}

.user-menu-item.active {
  background: #e8f4fd;
  color: #0ea5e9;
}

.user-avatar-small {
  font-size: 14px;
}

/* 历史记录侧边栏 */
.history-sidebar {
  position: fixed;
  right: -320px;
  top: 0;
  width: 320px;
  height: 100vh;
  background: white;
  box-shadow: -5px 0 20px rgba(0, 0, 0, 0.1);
  z-index: 1000;
  transition: right 0.3s ease;
  display: flex;
  flex-direction: column;
}

.history-sidebar.open {
  right: 0;
}

.history-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.history-header h3 {
  margin: 0;
  font-size: 16px;
  color: #333;
}

.history-header .close-btn {
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  color: #999;
  padding: 5px;
}

.history-header .close-btn:hover {
  color: #333;
}

.history-list {
  flex: 1;
  overflow-y: auto;
  padding: 10px;
}

.history-item {
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  margin-bottom: 8px;
  transition: background 0.2s;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.history-item:hover {
  background: #f5f5f5;
}

.history-item.active {
  background: #e8f4fd;
}

.history-content {
  flex: 1;
  min-width: 0;
}

.history-title {
  font-size: 14px;
  color: #333;
  margin-bottom: 4px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.history-time {
  font-size: 12px;
  color: #999;
}

.history-empty {
  text-align: center;
  color: #999;
  padding: 40px 20px;
  font-size: 14px;
}

.history-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.3);
  z-index: 999;
}

.delete-btn {
  background: none;
  border: none;
  font-size: 14px;
  cursor: pointer;
  padding: 5px;
  opacity: 0.5;
  transition: opacity 0.2s;
}

.delete-btn:hover {
  opacity: 1;
}

/* 消息区域样式 */
.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  background: #f8f9fa;
}

.message {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message.user {
  flex-direction: row-reverse;
}

.message .avatar {
  font-size: 32px;
  flex-shrink: 0;
}

.message .content {
  max-width: 70%;
}

.message .bubble {
  padding: 12px 16px;
  border-radius: 18px;
  word-wrap: break-word;
  line-height: 1.5;
}

.message.bot .bubble {
  background: white;
  color: #333;
  border-bottom-left-radius: 4px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.message.user .bubble {
  background: linear-gradient(135deg, #0ea5e9 0%, #06b6d4 100%);
  color: white;
  border-bottom-right-radius: 4px;
}

.message .time {
  font-size: 11px;
  color: #999;
  margin-top: 5px;
  text-align: right;
}

/* 加载动画 */
.loading {
  display: flex;
  gap: 4px;
  padding: 16px 20px !important;
}

.dot {
  width: 8px;
  height: 8px;
  background: #999;
  border-radius: 50%;
  animation: bounce 1.4s infinite ease-in-out both;
}

.dot:nth-child(1) { animation-delay: -0.32s; }
.dot:nth-child(2) { animation-delay: -0.16s; }

@keyframes bounce {
  0%, 80%, 100% {
    transform: scale(0);
  }
  40% {
    transform: scale(1);
  }
}

/* 输入区域样式 */
.chat-input {
  padding: 20px;
  background: white;
  border-top: 1px solid #eee;
  display: flex;
  gap: 10px;
}

.chat-input input {
  flex: 1;
  padding: 12px 20px;
  border: 2px solid #e0e0e0;
  border-radius: 25px;
  font-size: 15px;
  outline: none;
  transition: border-color 0.3s;
}

.chat-input input:focus {
  border-color: #0ea5e9;
}

.chat-input input:disabled {
  background: #f5f5f5;
  cursor: not-allowed;
}

.chat-input button {
  padding: 12px 30px;
  background: linear-gradient(135deg, #0ea5e9 0%, #06b6d4 100%);
  color: white;
  border: none;
  border-radius: 25px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.chat-input button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(14, 165, 233, 0.4);
}

.chat-input button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.chat-input .stop-btn {
  background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
}

.chat-input .stop-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(239, 68, 68, 0.3);
}

/* 滚动条样式 */
.chat-messages::-webkit-scrollbar {
  width: 6px;
}

.chat-messages::-webkit-scrollbar-track {
  background: transparent;
}

.chat-messages::-webkit-scrollbar-thumb {
  background: #ccc;
  border-radius: 3px;
}

.chat-messages::-webkit-scrollbar-thumb:hover {
  background: #aaa;
}

/* 响应式设计 */
@media (max-width: 600px) {
  .chat-container {
    width: 100%;
    height: 100vh;
    border-radius: 0;
  }

  .message .content {
    max-width: 80%;
  }
}

/* Markdown 样式 */
.markdown-body {
  font-size: 14px;
  line-height: 1.6;
}

.markdown-body p {
  margin: 0 0 10px 0;
}

.markdown-body p:last-child {
  margin-bottom: 0;
}

.markdown-body strong {
  font-weight: 600;
}

.markdown-body em {
  font-style: italic;
}

.markdown-body code {
  background: rgba(0, 0, 0, 0.06);
  padding: 2px 6px;
  border-radius: 4px;
  font-family: 'Consolas', 'Monaco', monospace;
  font-size: 13px;
}

.markdown-body pre {
  background: #1e1e1e;
  color: #d4d4d4;
  padding: 12px;
  border-radius: 8px;
  overflow-x: auto;
  margin: 10px 0;
}

.markdown-body pre code {
  background: none;
  padding: 0;
  color: inherit;
}

.markdown-body table {
  border-collapse: collapse;
  width: 100%;
  min-width: 500px;
  margin: 10px 0;
  font-size: 13px;
  display: block;
  overflow-x: auto;
  white-space: nowrap;
}

.markdown-body th,
.markdown-body td {
  border: 1px solid #e0e0e0;
  padding: 8px 12px;
  text-align: left;
  min-width: 100px;
}

.markdown-body th {
  background: #f5f5f5;
  font-weight: 600;
}

.markdown-body tr:nth-child(even) {
  background: #fafafa;
}

.markdown-body ul,
.markdown-body ol {
  margin: 10px 0;
  padding-left: 20px;
}

.markdown-body li {
  margin: 4px 0;
}

.markdown-body blockquote {
  border-left: 4px solid #0ea5e9;
  margin: 10px 0;
  padding: 8px 12px;
  background: rgba(14, 165, 233, 0.1);
  color: #555;
}

.markdown-body h1,
.markdown-body h2,
.markdown-body h3,
.markdown-body h4 {
  margin: 15px 0 10px 0;
  font-weight: 600;
}

.markdown-body h1 { font-size: 18px; }
.markdown-body h2 { font-size: 16px; }
.markdown-body h3 { font-size: 15px; }
.markdown-body h4 { font-size: 14px; }

.markdown-body hr {
  border: none;
  border-top: 1px solid #e0e0e0;
  margin: 15px 0;
}

/* 推荐问题样式 */
.recommendations {
  margin-top: 10px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
}

.rec-label {
  font-size: 12px;
  color: #888;
  white-space: nowrap;
}

.rec-btn {
  padding: 6px 14px;
  background: #f0f7ff;
  color: #0ea5e9;
  border: 1px solid #cce4f7;
  border-radius: 16px;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
}

.rec-btn:hover {
  background: #0ea5e9;
  color: white;
  border-color: #0ea5e9;
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(14, 165, 233, 0.3);
}

/* ==================== HITL 确认弹窗样式 ==================== */

.hitl-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
  backdrop-filter: blur(4px);
}

.hitl-dialog {
  background: white;
  border-radius: 16px;
  padding: 28px 32px;
  max-width: 480px;
  width: 90%;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.25);
  animation: hitlSlideIn 0.3s ease;
}

@keyframes hitlSlideIn {
  from {
    opacity: 0;
    transform: translateY(20px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.hitl-icon {
  font-size: 36px;
  text-align: center;
  margin-bottom: 12px;
}

.hitl-title {
  font-size: 18px;
  font-weight: 600;
  color: #333;
  text-align: center;
  margin-bottom: 20px;
}

.hitl-items {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.hitl-item {
  background: #fefce8;
  border: 1px solid #fbbf24;
  border-radius: 10px;
  padding: 14px 16px;
}

.hitl-item-msg {
  font-size: 14px;
  color: #78350f;
  margin-bottom: 12px;
  font-weight: 500;
}

.hitl-item-actions {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
}

.hitl-btn {
  padding: 8px 18px;
  border-radius: 8px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  border: none;
  transition: all 0.2s;
}

.hitl-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.hitl-btn-confirm {
  background: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);
  color: white;
}

.hitl-btn-confirm:hover:not(:disabled) {
  box-shadow: 0 4px 12px rgba(34, 197, 94, 0.35);
  transform: translateY(-1px);
}

.hitl-btn-reject {
  background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
  color: white;
}

.hitl-btn-reject:hover:not(:disabled) {
  box-shadow: 0 4px 12px rgba(239, 68, 68, 0.35);
  transform: translateY(-1px);
}

.hitl-loading {
  text-align: center;
  color: #666;
  font-size: 14px;
  margin-top: 16px;
  padding: 8px;
}
</style>
