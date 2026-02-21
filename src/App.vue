<template>
  <div id="app">
    <!-- 顶部导航栏 -->
    <header class="app-header">
      <div class="header-content">
        <div class="logo-section">
          <div class="logo-icon">🏸</div>
          <h1>羽毛球比赛计分系统</h1>
        </div>
        <nav class="main-nav">
          <ul class="nav-links">
            <li>
              <button 
                @click="activeTab = 'scoreboard'" 
                class="nav-btn" 
                :class="{ 'active': activeTab === 'scoreboard' }"
              >
                <span class="nav-icon">📊</span>
                <span class="nav-text">计分板</span>
              </button>
            </li>
            <li>
              <button 
                @click="activeTab = 'players'" 
                class="nav-btn" 
                :class="{ 'active': activeTab === 'players' }"
              >
                <span class="nav-icon">👥</span>
                <span class="nav-text">球员管理</span>
              </button>
            </li>
            <li>
              <button 
                @click="activeTab = 'history'" 
                class="nav-btn" 
                :class="{ 'active': activeTab === 'history' }"
              >
                <span class="nav-icon">📋</span>
                <span class="nav-text">比赛历史</span>
              </button>
            </li>
          </ul>
        </nav>
      </div>
    </header>
    
    <!-- 主要内容区域 -->
    <main class="main-content">
      <ScoreBoard 
        v-if="activeTab === 'scoreboard'" 
        ref="scoreBoardRef"
        @matchEnded="handleMatchEnded"
      />
      <PlayerManager v-if="activeTab === 'players'" />
      <MatchHistory 
        v-if="activeTab === 'history'" 
        ref="matchHistoryRef"
      />
    </main>
    
    <!-- 页脚 -->
    <footer class="app-footer">
      <p>© 2026 羽毛球比赛计分系统 | 专业、高效的比赛计分工具</p>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ScoreBoard from './components/ScoreBoard.vue'
import PlayerManager from './components/PlayerManager.vue'
import MatchHistory from './components/MatchHistory.vue'

const activeTab = ref('scoreboard')
const scoreBoardRef = ref<InstanceType<typeof ScoreBoard> | null>(null)
const matchHistoryRef = ref<InstanceType<typeof MatchHistory> | null>(null)

// 处理比赛结束事件
const handleMatchEnded = (match: any) => {
  if (matchHistoryRef.value) {
    matchHistoryRef.value.addMatch(match)
  }
}
</script>

<style>
/* 全局重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-size: 16px;
  line-height: 1.6;
  color: #333;
}

/* 主应用容器 */
#app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  flex-direction: column;
}

/* 头部导航 */
.app-header {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(15px);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  padding: 1rem 0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo-icon {
  font-size: 2.5rem;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

.logo-section h1 {
  font-size: 1.8rem;
  font-weight: 700;
  color: #fff;
  margin: 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

/* 导航链接 */
.main-nav ul {
  display: flex;
  gap: 0.5rem;
  list-style: none;
}

.nav-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.8rem 1.5rem;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  color: #fff;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.nav-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.nav-btn.active {
  background: linear-gradient(135deg, #4CAF50, #45a049);
  border-color: #4CAF50;
  box-shadow: 0 4px 15px rgba(76, 175, 80, 0.4);
}

.nav-icon {
  font-size: 1.2rem;
}

/* 主要内容 */
.main-content {
  flex: 1;
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
  padding: 2rem;
}

/* 页脚 */
.app-footer {
  background: rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
  padding: 1.5rem 0;
  text-align: center;
  color: rgba(255, 255, 255, 0.8);
  margin-top: 2rem;
}

.app-footer p {
  margin: 0;
  font-size: 0.9rem;
}

/* 响应式设计 */
@media (max-width: 992px) {
  .header-content {
    flex-direction: column;
    text-align: center;
    padding: 0 1rem;
  }
  
  .logo-section {
    justify-content: center;
  }
  
  .main-nav ul {
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .main-content {
    padding: 1.5rem;
  }
}

@media (max-width: 768px) {
  .logo-section h1 {
    font-size: 1.5rem;
  }
  
  .logo-icon {
    font-size: 2rem;
  }
  
  .nav-btn {
    padding: 0.7rem 1.2rem;
    font-size: 0.9rem;
  }
  
  .nav-text {
    display: none;
  }
  
  .nav-icon {
    font-size: 1.3rem;
  }
  
  .main-content {
    padding: 1rem;
  }
}

@media (max-width: 480px) {
  .main-nav ul {
    gap: 0.3rem;
  }
  
  .nav-btn {
    padding: 0.6rem 1rem;
  }
  
  .logo-section h1 {
    font-size: 1.3rem;
  }
  
  .logo-icon {
    font-size: 1.8rem;
  }
}
</style>