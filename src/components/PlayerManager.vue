<template>
  <div class="player-manager">
    <h2>球员管理</h2>
    
    <!-- 添加球员表单 -->
    <div class="add-player-form">
      <h3>添加球员</h3>
      <div class="form-row">
        <div class="form-group">
          <label>姓名:</label>
          <input type="text" v-model="newPlayer.name" placeholder="输入球员姓名" class="form-control">
        </div>
        <div class="form-group">
          <label>性别:</label>
          <select v-model="newPlayer.gender" class="form-control">
            <option value="male">男</option>
            <option value="female">女</option>
          </select>
        </div>
        <div class="form-group">
          <label>级别:</label>
          <select v-model="newPlayer.level" class="form-control">
            <option value="beginner">初级</option>
            <option value="intermediate">中级</option>
            <option value="advanced">高级</option>
          </select>
        </div>
        <button @click="addPlayer" class="btn btn-primary" :disabled="!newPlayer.name.trim()">添加</button>
      </div>
    </div>

    <!-- 球员列表 -->
    <div class="player-list">
      <h3>球员列表</h3>
      <div class="search-bar">
        <input type="text" v-model="searchQuery" placeholder="搜索球员..." class="form-control">
      </div>
      <table class="player-table">
        <thead>
          <tr>
            <th>姓名</th>
            <th>性别</th>
            <th>级别</th>
            <th>操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="player in filteredPlayers" :key="player.id">
            <td>{{ player.name }}</td>
            <td>{{ player.gender === 'male' ? '男' : '女' }}</td>
            <td>{{ player.level === 'beginner' ? '初级' : player.level === 'intermediate' ? '中级' : '高级' }}</td>
            <td>
              <button @click="editPlayer(player)" class="btn btn-sm btn-warning">编辑</button>
              <button @click="deletePlayer(player.id)" class="btn btn-sm btn-danger">删除</button>
            </td>
          </tr>
        </tbody>
      </table>
      <div v-if="filteredPlayers.length === 0" class="empty-message">
        暂无球员数据
      </div>
    </div>

    <!-- 编辑球员弹窗 -->
    <div v-if="editingPlayer" class="modal-overlay" @click="cancelEdit">
      <div class="modal-content" @click.stop>
        <h3>编辑球员</h3>
        <div class="form-group">
          <label>姓名:</label>
          <input type="text" v-model="editForm.name" placeholder="输入球员姓名" class="form-control">
        </div>
        <div class="form-group">
          <label>性别:</label>
          <select v-model="editForm.gender" class="form-control">
            <option value="male">男</option>
            <option value="female">女</option>
          </select>
        </div>
        <div class="form-group">
          <label>级别:</label>
          <select v-model="editForm.level" class="form-control">
            <option value="beginner">初级</option>
            <option value="intermediate">中级</option>
            <option value="advanced">高级</option>
          </select>
        </div>
        <div class="modal-actions">
          <button @click="saveEdit" class="btn btn-primary" :disabled="!editForm.name.trim()">保存</button>
          <button @click="cancelEdit" class="btn btn-secondary">取消</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

// 球员类型定义
interface Player {
  id: string
  name: string
  gender: 'male' | 'female'
  level: 'beginner' | 'intermediate' | 'advanced'
}

// 状态管理
const players = ref<Player[]>([
  { id: '1', name: '张三', gender: 'male', level: 'advanced' },
  { id: '2', name: '李四', gender: 'male', level: 'intermediate' },
  { id: '3', name: '王五', gender: 'female', level: 'beginner' }
])
const newPlayer = ref({ name: '', gender: 'male' as 'male' | 'female', level: 'beginner' as 'beginner' | 'intermediate' | 'advanced' })
const searchQuery = ref('')
const editingPlayer = ref<Player | null>(null)
const editForm = ref({ name: '', gender: 'male' as 'male' | 'female', level: 'beginner' as 'beginner' | 'intermediate' | 'advanced' })

// 过滤球员列表
const filteredPlayers = computed(() => {
  if (!searchQuery.value.trim()) {
    return players.value
  }
  const query = searchQuery.value.toLowerCase()
  return players.value.filter(player => 
    player.name.toLowerCase().includes(query)
  )
})

// 添加球员
const addPlayer = () => {
  if (!newPlayer.value.name.trim()) return
  
  const newId = Date.now().toString()
  players.value.push({
    id: newId,
    ...newPlayer.value
  })
  
  // 重置表单
  newPlayer.value = { name: '', gender: 'male', level: 'beginner' }
  
  // 保存到本地存储
  savePlayersToLocalStorage()
}

// 编辑球员
const editPlayer = (player: Player) => {
  editingPlayer.value = player
  editForm.value = { ...player }
}

// 保存编辑
const saveEdit = () => {
  if (!editForm.value.name.trim() || !editingPlayer.value) return
  
  const index = players.value.findIndex(p => p.id === editingPlayer.value?.id)
  if (index !== -1) {
    players.value[index] = {
      id: editingPlayer.value.id,
      ...editForm.value
    }
  }
  
  editingPlayer.value = null
  
  // 保存到本地存储
  savePlayersToLocalStorage()
}

// 取消编辑
const cancelEdit = () => {
  editingPlayer.value = null
}

// 删除球员
const deletePlayer = (id: string) => {
  players.value = players.value.filter(player => player.id !== id)
  
  // 保存到本地存储
  savePlayersToLocalStorage()
}

// 保存到本地存储
const savePlayersToLocalStorage = () => {
  localStorage.setItem('badminton_players', JSON.stringify(players.value))
}

// 从本地存储加载
const loadPlayersFromLocalStorage = () => {
  const savedPlayers = localStorage.getItem('badminton_players')
  if (savedPlayers) {
    players.value = JSON.parse(savedPlayers)
  }
}

// 组件挂载时加载数据
loadPlayersFromLocalStorage()

// 暴露球员列表给父组件
defineExpose({
  players
})
</script>

<style scoped>
.player-manager {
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

.player-manager h2 {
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

.player-manager h3 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 1.25rem;
  color: #ffeb3b;
  font-weight: 600;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  padding-bottom: 0.75rem;
}

/* 添加球员表单 */
.add-player-form {
  background: rgba(255, 255, 255, 0.08);
  padding: 1.5rem;
  border-radius: 16px;
  backdrop-filter: blur(10px);
  margin-bottom: 2rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.form-row {
  display: flex;
  gap: 1.5rem;
  align-items: flex-end;
  flex-wrap: wrap;
}

.form-group {
  flex: 1;
  min-width: 200px;
}

.form-group label {
  display: block;
  margin-bottom: 0.75rem;
  font-weight: 500;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.9);
}

.form-control {
  width: 100%;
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

/* 搜索栏 */
.search-bar {
  margin-bottom: 1.5rem;
}

.search-bar .form-control {
  max-width: 400px;
  margin: 0 auto;
}

/* 球员表格 */
.player-list {
  margin-top: 2rem;
}

.player-table {
  width: 100%;
  border-collapse: collapse;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  overflow: hidden;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.player-table th,
.player-table td {
  padding: 1rem 1.25rem;
  text-align: left;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  color: #fff;
}

.player-table th {
  background: rgba(255, 255, 255, 0.1);
  font-weight: 600;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.player-table tr:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateY(-1px);
  transition: all 0.3s ease;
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

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.btn-sm {
  padding: 0.5rem 1rem;
  font-size: 0.8rem;
  margin-right: 0.5rem;
  border-radius: 8px;
}

.btn-primary {
  background: linear-gradient(135deg, #4CAF50, #45a049);
  color: white;
  box-shadow: 0 4px 15px rgba(76, 175, 80, 0.3);
}

.btn-primary:hover {
  background: linear-gradient(135deg, #45a049, #3d8b40);
  box-shadow: 0 6px 20px rgba(76, 175, 80, 0.4);
}

.btn-secondary {
  background: linear-gradient(135deg, #9e9e9e, #757575);
  color: white;
  box-shadow: 0 4px 15px rgba(158, 158, 158, 0.3);
}

.btn-secondary:hover {
  background: linear-gradient(135deg, #757575, #616161);
  box-shadow: 0 6px 20px rgba(158, 158, 158, 0.4);
}

.btn-warning {
  background: linear-gradient(135deg, #ff9800, #f57c00);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 152, 0, 0.3);
}

.btn-warning:hover {
  background: linear-gradient(135deg, #f57c00, #ef6c00);
  box-shadow: 0 6px 20px rgba(255, 152, 0, 0.4);
}

.btn-danger {
  background: linear-gradient(135deg, #f44336, #d32f2f);
  color: white;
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

.modal-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 2rem;
}

/* 响应式设计 */
@media (max-width: 1024px) {
  .player-manager {
    padding: 1.5rem;
  }
  
  .form-row {
    gap: 1rem;
  }
  
  .form-group {
    min-width: 180px;
  }
}

@media (max-width: 768px) {
  .player-manager {
    padding: 1.25rem;
  }
  
  .player-manager h2 {
    font-size: 1.5rem;
  }
  
  .form-row {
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
  
  .player-table {
    font-size: 0.9rem;
  }
  
  .player-table th,
  .player-table td {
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
}

@media (max-width: 480px) {
  .player-manager {
    padding: 1rem;
  }
  
  .add-player-form,
  .player-table {
    padding: 1rem;
  }
  
  .modal-content {
    padding: 1.25rem;
  }
  
  .modal-actions {
    flex-direction: column;
  }
  
  .player-table th,
  .player-table td {
    padding: 0.625rem 0.75rem;
    font-size: 0.8rem;
  }
  
  .empty-message {
    padding: 2rem;
  }
}
</style>