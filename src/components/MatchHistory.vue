<template>
  <div class="match-history">
    <h2>比赛历史</h2>
    
    <!-- 搜索和筛选 -->
    <div class="filters">
      <div class="search-bar">
        <input type="text" v-model="searchQuery" placeholder="搜索比赛..." class="form-control">
      </div>
      <div class="filter-row">
        <div class="form-group">
          <label>比赛类型:</label>
          <select v-model="filterType" class="form-control">
            <option value="all">全部</option>
            <option value="singles">单打</option>
            <option value="doubles">双打</option>
          </select>
        </div>
        <div class="form-group">
          <label>日期范围:</label>
          <input type="date" v-model="filterDate" class="form-control">
        </div>
        <button @click="clearFilters" class="btn btn-secondary">清空筛选</button>
      </div>
    </div>

    <!-- 比赛记录列表 -->
    <div class="match-list">
      <h3>比赛记录</h3>
      <table class="match-table">
        <thead>
          <tr>
            <th>日期</th>
            <th>比赛类型</th>
            <th>队伍 A</th>
            <th>队伍 B</th>
            <th>比分</th>
            <th>获胜者</th>
            <th>操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="match in filteredMatches" :key="match.id">
            <td>{{ formatDate(match.date) }}</td>
            <td>{{ match.type === 'singles' ? '单打' : '双打' }}</td>
            <td>{{ match.teamA }}</td>
            <td>{{ match.teamB }}</td>
            <td>{{ formatScore(match.scores) }}</td>
            <td>{{ match.winner }}</td>
            <td>
              <button @click="viewMatchDetails(match)" class="btn btn-sm btn-info">详情</button>
              <button @click="deleteMatch(match.id)" class="btn btn-sm btn-danger">删除</button>
            </td>
          </tr>
        </tbody>
      </table>
      <div v-if="filteredMatches.length === 0" class="empty-message">
        暂无比赛记录
      </div>
    </div>

    <!-- 比赛详情弹窗 -->
    <div v-if="selectedMatch" class="modal-overlay" @click="closeDetails">
      <div class="modal-content" @click.stop>
        <h3>比赛详情</h3>
        <div class="match-details">
          <div class="detail-item">
            <span class="label">日期:</span>
            <span class="value">{{ formatDate(selectedMatch.date) }}</span>
          </div>
          <div class="detail-item">
            <span class="label">比赛类型:</span>
            <span class="value">{{ selectedMatch.type === 'singles' ? '单打' : '双打' }}</span>
          </div>
          <div class="detail-item">
            <span class="label">队伍 A:</span>
            <span class="value">{{ selectedMatch.teamA }}</span>
          </div>
          <div class="detail-item">
            <span class="label">队伍 B:</span>
            <span class="value">{{ selectedMatch.teamB }}</span>
          </div>
          <div class="detail-item">
            <span class="label">每局比分:</span>
            <span class="value">{{ formatDetailedScore(selectedMatch.scores) }}</span>
          </div>
          <div class="detail-item">
            <span class="label">获胜者:</span>
            <span class="value winner">{{ selectedMatch.winner }}</span>
          </div>
        </div>
        <button @click="closeDetails" class="btn btn-secondary">关闭</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// 比赛记录类型定义
interface Match {
  id: string
  date: string
  type: 'singles' | 'doubles'
  teamA: string
  teamB: string
  scores: { teamA: number[], teamB: number[] }
  winner: string
}

// 状态管理
const matches = ref<Match[]>([])
const searchQuery = ref('')
const filterType = ref('all')
const filterDate = ref('')
const selectedMatch = ref<Match | null>(null)

// 过滤比赛记录
const filteredMatches = computed(() => {
  return matches.value.filter(match => {
    // 搜索过滤
    const matchesSearch = !searchQuery.value.trim() || 
      match.teamA.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      match.teamB.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      match.winner.toLowerCase().includes(searchQuery.value.toLowerCase())
    
    // 类型过滤
    const matchesType = filterType.value === 'all' || match.type === filterType.value
    
    // 日期过滤
    const matchesDate = !filterDate.value || match.date.startsWith(filterDate.value)
    
    return matchesSearch && matchesType && matchesDate
  }).sort((a, b) => new Date(b.date).getTime() - new Date(a.date).getTime())
})

// 格式化日期
const formatDate = (dateString: string) => {
  const date = new Date(dateString)
  return date.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}

// 格式化比分
const formatScore = (scores: { teamA: number[], teamB: number[] }) => {
  return scores.teamA.map((a, i) => `${a}-${scores.teamB[i]}`).join(', ')
}

// 格式化详细比分
const formatDetailedScore = (scores: { teamA: number[], teamB: number[] }) => {
  return scores.teamA.map((a, i) => `第${i+1}局: ${a}-${scores.teamB[i]}`).join('\n')
}

// 查看比赛详情
const viewMatchDetails = (match: Match) => {
  selectedMatch.value = match
}

// 关闭详情
const closeDetails = () => {
  selectedMatch.value = null
}

// 删除比赛记录
const deleteMatch = (id: string) => {
  matches.value = matches.value.filter(match => match.id !== id)
  saveMatchesToLocalStorage()
}

// 清空筛选
const clearFilters = () => {
  searchQuery.value = ''
  filterType.value = 'all'
  filterDate.value = ''
}

// 保存到本地存储
const saveMatchesToLocalStorage = () => {
  localStorage.setItem('badminton_matches', JSON.stringify(matches.value))
}

// 从本地存储加载
const loadMatchesFromLocalStorage = () => {
  const savedMatches = localStorage.getItem('badminton_matches')
  if (savedMatches) {
    matches.value = JSON.parse(savedMatches)
  }
}

// 组件挂载时加载数据
onMounted(() => {
  loadMatchesFromLocalStorage()
})

// 暴露添加比赛记录的方法给父组件
defineExpose({
  addMatch: (match: Omit<Match, 'id' | 'date'>) => {
    const newMatch: Match = {
      id: Date.now().toString(),
      date: new Date().toISOString(),
      ...match
    }
    matches.value.unshift(newMatch)
    saveMatchesToLocalStorage()
  }
})
</script>

<style scoped>
.match-history {
  max-width: 1000px;
  margin: 0 auto;
  padding: 2rem;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(15px);
  border-radius: 20px;
  color: #fff;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.match-history h2 {
  margin-top: 0;
  margin-bottom: 2rem;
  font-size: 2rem;
  text-align: center;
  background: linear-gradient(90deg, #fff, #f0f0f0);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 700;
}

.match-history h3 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 1.25rem;
  color: #ffeb3b;
  font-weight: 600;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  padding-bottom: 0.75rem;
}

/* 搜索和筛选 */
.filters {
  margin-bottom: 2rem;
}

.search-bar {
  margin-bottom: 1.5rem;
}

.search-bar .form-control {
  max-width: 400px;
  margin: 0 auto;
}

.filter-row {
  display: flex;
  gap: 1.5rem;
  align-items: flex-end;
  flex-wrap: wrap;
  background: rgba(255, 255, 255, 0.08);
  padding: 1.5rem;
  border-radius: 16px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.form-group {
  display: flex;
  flex-direction: column;
  min-width: 200px;
  flex: 1;
}

.form-group label {
  margin-bottom: 0.75rem;
  font-weight: 500;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.9);
}

.form-control {
  padding: 0.875rem 1.25rem;
  border: 2px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  font-size: 1rem;
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
  transition: all 0.3s ease;
}

.form-control:focus {
  outline: none;
  border-color: #4CAF50;
  box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.2);
}

.form-control::placeholder {
  color: rgba(255, 255, 255, 0.6);
}

/* 比赛记录列表 */
.match-list {
  margin-top: 2rem;
}

.match-table {
  width: 100%;
  border-collapse: collapse;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  overflow: hidden;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.match-table th,
.match-table td {
  padding: 1rem 1.25rem;
  text-align: left;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  color: #fff;
  transition: all 0.3s ease;
}

.match-table th {
  background: rgba(255, 255, 255, 0.1);
  font-weight: 600;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.match-table tr:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateY(-1px);
}

.empty-message {
  text-align: center;
  padding: 3rem;
  color: rgba(255, 255, 255, 0.6);
  background: rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  margin-top: 1.5rem;
}

/* 按钮样式 */
.btn {
  padding: 0.875rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  color: #fff;
  position: relative;
  overflow: hidden;
  z-index: 1;
}

.btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s ease;
  z-index: -1;
}

.btn:hover::before {
  left: 100%;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
}

.btn-sm {
  padding: 0.5rem 1rem;
  font-size: 0.8rem;
  margin-right: 0.5rem;
  border-radius: 8px;
}

.btn-primary {
  background: linear-gradient(135deg, #4CAF50, #45a049);
  box-shadow: 0 4px 15px rgba(76, 175, 80, 0.3);
}

.btn-primary:hover {
  background: linear-gradient(135deg, #45a049, #3d8b40);
  box-shadow: 0 6px 20px rgba(76, 175, 80, 0.4);
}

.btn-secondary {
  background: linear-gradient(135deg, #9e9e9e, #757575);
  box-shadow: 0 4px 15px rgba(158, 158, 158, 0.3);
}

.btn-secondary:hover {
  background: linear-gradient(135deg, #757575, #616161);
  box-shadow: 0 6px 20px rgba(158, 158, 158, 0.4);
}

.btn-info {
  background: linear-gradient(135deg, #2196F3, #1976D2);
  box-shadow: 0 4px 15px rgba(33, 150, 243, 0.3);
}

.btn-info:hover {
  background: linear-gradient(135deg, #1976D2, #1565C0);
  box-shadow: 0 6px 20px rgba(33, 150, 243, 0.4);
}

.btn-danger {
  background: linear-gradient(135deg, #f44336, #d32f2f);
  box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
}

.btn-danger:hover {
  background: linear-gradient(135deg, #d32f2f, #c62828);
  box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
}

/* 弹窗样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  backdrop-filter: blur(5px);
}

.modal-content {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(15px);
  padding: 2rem;
  border-radius: 20px;
  min-width: 450px;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #fff;
}

.modal-content h3 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  text-align: center;
  color: #ffeb3b;
  border-bottom: none;
  padding-bottom: 0;
}

.match-details {
  margin-bottom: 2rem;
}

.detail-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  transition: all 0.3s ease;
}

.detail-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-1px);
}

.detail-item .label {
  font-weight: 600;
  opacity: 0.8;
  color: rgba(255, 255, 255, 0.9);
}

.detail-item .value {
  font-weight: 500;
  color: #fff;
}

.detail-item .value.winner {
  color: #ffeb3b;
  font-weight: 700;
  text-shadow: 0 0 10px rgba(255, 235, 59, 0.5);
}

/* 响应式设计 */
@media (max-width: 1024px) {
  .match-history {
    padding: 1.5rem;
  }
  
  .filter-row {
    gap: 1rem;
    padding: 1.25rem;
  }
  
  .form-group {
    min-width: 180px;
  }
}

@media (max-width: 768px) {
  .match-history {
    padding: 1.25rem;
  }
  
  .match-history h2 {
    font-size: 1.5rem;
  }
  
  .filter-row {
    flex-direction: column;
    align-items: stretch;
  }
  
  .form-group {
    min-width: auto;
  }
  
  .modal-content {
    min-width: 90%;
    margin: 1rem;
    padding: 1.5rem;
  }
  
  .match-table {
    font-size: 0.9rem;
  }
  
  .match-table th,
  .match-table td {
    padding: 0.75rem 1rem;
  }
  
  .search-bar .form-control {
    max-width: 100%;
  }
  
  .btn {
    width: 100%;
    margin-bottom: 0.5rem;
  }
  
  .btn-sm {
    width: auto;
    margin-right: 0.5rem;
    margin-bottom: 0;
  }
  
  .match-table th:nth-child(3),
  .match-table td:nth-child(3),
  .match-table th:nth-child(4),
  .match-table td:nth-child(4) {
    display: none;
  }
}

@media (max-width: 480px) {
  .match-history {
    padding: 1rem;
  }
  
  .filter-row {
    padding: 1rem;
  }
  
  .modal-content {
    padding: 1.25rem;
  }
  
  .detail-item {
    flex-direction: column;
    gap: 0.5rem;
    text-align: center;
  }
  
  .match-table th,
  .match-table td {
    padding: 0.625rem 0.75rem;
    font-size: 0.8rem;
  }
  
  .empty-message {
    padding: 2rem;
  }
}
</style>