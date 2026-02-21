<template>
  <div class="scoreboard">
    <div class="header">
      <h1>羽毛球比赛计分系统</h1>
      <div class="logo">🏸</div>
    </div>

    <div class="match-setup" v-if="!isMatchStarted">
      <h2>比赛设置</h2>
      <div class="setup-form">
        <div class="form-group">
          <label>比赛类型:</label>
          <select v-model="matchType" class="form-control">
            <option value="singles">单打</option>
            <option value="doubles">双打</option>
          </select>
        </div>
        <div class="form-group">
          <label>局数:</label>
          <select v-model="bestOf" class="form-control">
            <option value="1">1局</option>
            <option value="3">3局2胜</option>
            <option value="5">5局3胜</option>
          </select>
        </div>
        <div class="form-group">
          <label>每局分数:</label>
          <input type="number" v-model.number="pointsPerGame" class="form-control" min="1" placeholder="输入每局分数">
        </div>
        <div class="form-group">
          <label>队伍 A:</label>
          <select v-model="teamAName" class="form-control">
            <option value="">选择球员</option>
            <option v-for="player in players" :key="player.id" :value="player.name">{{ player.name }}</option>
          </select>
        </div>
        <div class="form-group">
          <label>队伍 B:</label>
          <select v-model="teamBName" class="form-control">
            <option value="">选择球员</option>
            <option v-for="player in players" :key="player.id" :value="player.name">{{ player.name }}</option>
          </select>
        </div>
        <div class="form-group">
          <label>第一局发球方:</label>
          <select v-model="firstGameServer" class="form-control">
            <option value="random">随机</option>
            <option value="teamA">{{ teamAName || '队伍 A' }}</option>
            <option value="teamB">{{ teamBName || '队伍 B' }}</option>
          </select>
        </div>
        <button @click="startMatch" class="btn btn-primary" :disabled="!teamAName || !teamBName">开始比赛</button>
      </div>
    </div>

    <div v-if="isMatchStarted" class="score-display">
      <div class="match-info">
        <div class="info-item">
          <span class="label">当前局数:</span>
          <span class="value">{{ currentGame }} / {{ bestOf }}</span>
        </div>
        <div class="info-item">
          <span class="label">发球方:</span>
          <span class="value serving-indicator" :class="servingTeam">{{ servingTeam === 'teamA' ? teamAName : teamBName }}</span>
        </div>
        <div v-if="matchWinner" class="info-item winner">
          <span class="label">比赛获胜者:</span>
          <span class="value">{{ matchWinner }}</span>
        </div>
      </div>

      <div class="teams">
        <div class="team team-a" :class="{ 'serving': servingTeam === 'teamA' }">
          <h3>{{ teamAName }}</h3>
          <div class="score">{{ scores.teamA }}</div>
          <div class="game-scores">
            <div v-for="(gameScore, index) in gameScores.teamA" :key="index" class="game-score">
              {{ gameScore }}
            </div>
          </div>
          <div class="controls">
            <button @click="addPoint('teamA')" class="btn btn-success" :disabled="!!matchWinner">+1</button>
            <button @click="removePoint('teamA')" class="btn btn-danger" :disabled="!!matchWinner">-1</button>
          </div>
        </div>
        <div class="vs">VS</div>
        <div class="team team-b" :class="{ 'serving': servingTeam === 'teamB' }">
          <h3>{{ teamBName }}</h3>
          <div class="score">{{ scores.teamB }}</div>
          <div class="game-scores">
            <div v-for="(gameScore, index) in gameScores.teamB" :key="index" class="game-score">
              {{ gameScore }}
            </div>
          </div>
          <div class="controls">
            <button @click="addPoint('teamB')" class="btn btn-success" :disabled="!!matchWinner">+1</button>
            <button @click="removePoint('teamB')" class="btn btn-danger" :disabled="!!matchWinner">-1</button>
          </div>
        </div>
      </div>

      <div class="match-controls">
        <button @click="endGame" class="btn btn-warning" :disabled="!!matchWinner">结束本局</button>
        <button @click="resetMatch" class="btn btn-secondary">重置比赛</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

// 注入父组件方法
const emit = defineEmits(['matchEnded'])

// 球员类型定义
interface Player {
  id: string
  name: string
  gender: 'male' | 'female'
  level: 'beginner' | 'intermediate' | 'advanced'
}

// 比赛设置
const matchType = ref('singles')
const bestOf = ref(3)
const pointsPerGame = ref(21)
const isMatchStarted = ref(false)
const teamAName = ref('')
const teamBName = ref('')
const firstGameServer = ref('random')

// 球员数据
const players = ref<Player[]>([
  { id: '1', name: '张三', gender: 'male', level: 'advanced' },
  { id: '2', name: '李四', gender: 'male', level: 'intermediate' },
  { id: '3', name: '王五', gender: 'female', level: 'beginner' }
])

// 计分相关
const scores = ref({ teamA: 0, teamB: 0 })
const gameScores = ref({ teamA: [] as number[], teamB: [] as number[] })
const currentGame = ref(1)
const servingTeam = ref('teamA')
const matchWinner = ref('')

// 从本地存储加载球员数据
const loadPlayersFromLocalStorage = () => {
  const savedPlayers = localStorage.getItem('badminton_players')
  if (savedPlayers) {
    players.value = JSON.parse(savedPlayers)
  }
}

// 开始比赛
const startMatch = () => {
  isMatchStarted.value = true
  resetScores()
}

// 重置分数
const resetScores = () => {
  scores.value = { teamA: 0, teamB: 0 }
  gameScores.value = { teamA: [], teamB: [] }
  currentGame.value = 1
  // 根据选择设置第一局发球方
  if (firstGameServer.value === 'random') {
    servingTeam.value = Math.random() > 0.5 ? 'teamA' : 'teamB'
  } else {
    servingTeam.value = firstGameServer.value
  }
  matchWinner.value = ''
}

// 添加分数
const addPoint = (team: 'teamA' | 'teamB') => {
  scores.value[team]++
  // 检查是否需要交换发球权
  if ((scores.value.teamA + scores.value.teamB + 1) % 2 === 0) {
    servingTeam.value = servingTeam.value === 'teamA' ? 'teamB' : 'teamA'
  }
  // 检查是否获胜
  checkGameWinner()
}

// 减少分数
const removePoint = (team: 'teamA' | 'teamB') => {
  if (scores.value[team] > 0) {
    scores.value[team]--
  }
}

// 检查本局获胜者
const checkGameWinner = () => {
  const { teamA, teamB } = scores.value
  const points = pointsPerGame.value
  
  if ((teamA >= points || teamB >= points) && Math.abs(teamA - teamB) >= 2) {
    // 本局结束
    gameScores.value.teamA.push(teamA)
    gameScores.value.teamB.push(teamB)
    
    // 计算获胜局数
    const teamAWins = gameScores.value.teamA.reduce((wins, score, index) => {
      return score > gameScores.value.teamB[index] ? wins + 1 : wins
    }, 0)
    
    const teamBWins = gameScores.value.teamB.reduce((wins, score, index) => {
      return score > gameScores.value.teamA[index] ? wins + 1 : wins
    }, 0)
    
    const requiredWins = Math.ceil(bestOf.value / 2)
    
    if (teamAWins >= requiredWins) {
      matchWinner.value = teamAName.value
      saveMatchRecord()
    } else if (teamBWins >= requiredWins) {
      matchWinner.value = teamBName.value
      saveMatchRecord()
    } else {
      // 开始下一局，发球方为上一局的获胜者
      currentGame.value++
      scores.value = { teamA: 0, teamB: 0 }
      // 上一局的获胜者作为下一局的发球方
      servingTeam.value = teamA > teamB ? 'teamA' : 'teamB'
    }
  }
}

// 结束本局
const endGame = () => {
  const { teamA, teamB } = scores.value
  if (teamA > teamB || teamB > teamA) {
    gameScores.value.teamA.push(teamA)
    gameScores.value.teamB.push(teamB)
    
    // 计算获胜局数
    const teamAWins = gameScores.value.teamA.reduce((wins, score, index) => {
      return score > gameScores.value.teamB[index] ? wins + 1 : wins
    }, 0)
    
    const teamBWins = gameScores.value.teamB.reduce((wins, score, index) => {
      return score > gameScores.value.teamA[index] ? wins + 1 : wins
    }, 0)
    
    const requiredWins = Math.ceil(bestOf.value / 2)
    
    if (teamAWins >= requiredWins) {
      matchWinner.value = teamAName.value
      saveMatchRecord()
    } else if (teamBWins >= requiredWins) {
      matchWinner.value = teamBName.value
      saveMatchRecord()
    } else {
      // 开始下一局，发球方为上一局的获胜者
      currentGame.value++
      scores.value = { teamA: 0, teamB: 0 }
      // 上一局的获胜者作为下一局的发球方
      servingTeam.value = teamA > teamB ? 'teamA' : 'teamB'
    }
  }
}

// 保存比赛记录
const saveMatchRecord = () => {
  const matchRecord = {
    type: matchType.value,
    teamA: teamAName.value,
    teamB: teamBName.value,
    scores: { ...gameScores.value },
    winner: matchWinner.value
  }
  
  // 发送事件给父组件
  emit('matchEnded', matchRecord)
  
  // 保存到本地存储作为备份
  saveToLocalStorage(matchRecord)
}

// 保存到本地存储
const saveToLocalStorage = (match: any) => {
  const matches = JSON.parse(localStorage.getItem('badminton_matches') || '[]')
  const newMatch = {
    id: Date.now().toString(),
    date: new Date().toISOString(),
    ...match
  }
  matches.unshift(newMatch)
  localStorage.setItem('badminton_matches', JSON.stringify(matches))
}

// 重置比赛
const resetMatch = () => {
  isMatchStarted.value = false
  resetScores()
}

// 组件挂载时加载球员数据
onMounted(() => {
  loadPlayersFromLocalStorage()
})
</script>

<style scoped>
.scoreboard {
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

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
}

.header h1 {
  font-size: 2rem;
  font-weight: 700;
  margin: 0;
  background: linear-gradient(90deg, #fff, #f0f0f0);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.logo {
  font-size: 3rem;
  animation: bounce 2s infinite;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.3));
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-15px);
  }
  60% {
    transform: translateY(-8px);
  }
}

/* 比赛设置 */
.match-setup {
  background: rgba(255, 255, 255, 0.08);
  padding: 2rem;
  border-radius: 16px;
  backdrop-filter: blur(10px);
  margin-bottom: 2rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.match-setup h2 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
  text-align: center;
  color: #ffeb3b;
  font-weight: 600;
}

.setup-form {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
  justify-content: center;
  align-items: flex-end;
}

.setup-form .form-group {
  min-width: 180px;
  flex: 1;
}

.form-group {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 180px;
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
  min-width: 150px;
  transition: all 0.3s ease;
}

.form-control:focus {
  outline: none;
  border-color: #4CAF50;
  box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.2);
}

.form-control option {
  color: #333;
}

/* 计分显示 */
.score-display {
  margin-top: 2rem;
}

.match-info {
  background: rgba(255, 255, 255, 0.08);
  padding: 1.5rem;
  border-radius: 16px;
  backdrop-filter: blur(10px);
  margin-bottom: 2rem;
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  gap: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.info-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  min-width: 120px;
  transition: all 0.3s ease;
}

.info-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

.info-item .label {
  font-size: 0.875rem;
  opacity: 0.8;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.info-item .value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #fff;
}

.info-item.winner {
  background: rgba(255, 235, 59, 0.2);
  border: 1px solid rgba(255, 235, 59, 0.3);
}

.info-item.winner .value {
  color: #ffeb3b;
  animation: pulse 1.5s infinite;
  font-size: 1.5rem;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
    text-shadow: 0 0 10px rgba(255, 235, 59, 0.5);
  }
  50% {
    transform: scale(1.1);
    text-shadow: 0 0 20px rgba(255, 235, 59, 0.8);
  }
}

.serving-indicator {
  position: relative;
  display: inline-block;
}

.serving-indicator::after {
  content: '⚪';
  position: absolute;
  right: -25px;
  top: 0;
  animation: serving 1.5s infinite;
  font-size: 1.2rem;
}

@keyframes serving {
  0%, 100% {
    transform: scale(1);
    opacity: 1;
    filter: brightness(1);
  }
  50% {
    transform: scale(1.8);
    opacity: 0;
    filter: brightness(2);
  }
}

/* 队伍计分 */
.teams {
  display: flex;
  justify-content: space-around;
  align-items: center;
  margin-bottom: 2rem;
  gap: 2rem;
  flex-wrap: wrap;
}

.team {
  background: rgba(255, 255, 255, 0.08);
  padding: 2rem;
  border-radius: 20px;
  backdrop-filter: blur(10px);
  min-width: 280px;
  transition: all 0.4s ease;
  position: relative;
  border: 1px solid rgba(255, 255, 255, 0.1);
  flex: 1;
  max-width: 350px;
}

.team:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.25);
  border-color: rgba(255, 255, 255, 0.2);
}

.team.serving {
  border: 2px solid #ffeb3b;
  animation: glow 2s infinite;
  background: rgba(255, 235, 59, 0.1);
}

@keyframes glow {
  0%, 100% {
    box-shadow: 0 0 25px rgba(255, 235, 59, 0.3);
  }
  50% {
    box-shadow: 0 0 40px rgba(255, 235, 59, 0.6);
  }
}

.team h3 {
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
  font-weight: 600;
  color: #fff;
  text-align: center;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.score {
  font-size: 5rem;
  font-weight: bold;
  margin: 1.5rem 0;
  text-align: center;
  transition: all 0.3s ease;
  background: linear-gradient(135deg, #fff, #f0f0f0);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
}

.team.serving .score {
  background: linear-gradient(135deg, #ffeb3b, #ffc107);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 20px rgba(255, 235, 59, 0.5);
}

.game-scores {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.game-score {
  width: 50px;
  height: 50px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  transition: all 0.3s ease;
  border: 2px solid rgba(255, 255, 255, 0.2);
}

.game-score:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: scale(1.2);
  border-color: #4CAF50;
}

.vs {
  font-size: 4rem;
  font-weight: bold;
  color: rgba(255, 255, 255, 0.6);
  margin: 0 1.5rem;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
  font-family: 'Impact', sans-serif;
  letter-spacing: 2px;
}

/* 控制按钮 */
.controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-top: 1.5rem;
  flex-wrap: wrap;
}

.match-controls {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  margin-top: 2rem;
  flex-wrap: wrap;
  padding-top: 1.5rem;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

.btn {
  padding: 1rem 2rem;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  min-width: 140px;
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
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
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

.btn-success {
  background: linear-gradient(135deg, #2196F3, #1976D2);
  color: white;
  box-shadow: 0 4px 15px rgba(33, 150, 243, 0.3);
}

.btn-success:hover {
  background: linear-gradient(135deg, #1976D2, #1565C0);
  box-shadow: 0 6px 20px rgba(33, 150, 243, 0.4);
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

.btn-warning {
  background: linear-gradient(135deg, #ff9800, #f57c00);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 152, 0, 0.3);
}

.btn-warning:hover {
  background: linear-gradient(135deg, #f57c00, #ef6c00);
  box-shadow: 0 6px 20px rgba(255, 152, 0, 0.4);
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

/* 响应式设计 */
@media (max-width: 1024px) {
  .scoreboard {
    padding: 1.5rem;
  }
  
  .team {
    min-width: 250px;
    padding: 1.5rem;
  }
  
  .score {
    font-size: 4rem;
  }
  
  .vs {
    font-size: 3rem;
  }
}

@media (max-width: 768px) {
  .scoreboard {
    padding: 1.25rem;
  }
  
  .header {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }
  
  .header h1 {
    font-size: 1.5rem;
  }
  
  .logo {
    font-size: 2.5rem;
  }
  
  .setup-form {
    flex-direction: column;
    align-items: stretch;
  }
  
  .form-group {
    min-width: auto;
  }
  
  .form-control {
    min-width: auto;
  }
  
  .match-info {
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }
  
  .info-item {
    min-width: 100%;
    text-align: center;
  }
  
  .teams {
    flex-direction: column;
    gap: 1.5rem;
  }
  
  .team {
    min-width: 100%;
    max-width: 100%;
    padding: 1.5rem;
  }
  
  .score {
    font-size: 3.5rem;
  }
  
  .vs {
    font-size: 2.5rem;
    margin: 1rem 0;
  }
  
  .controls {
    flex-direction: column;
    align-items: stretch;
  }
  
  .btn {
    width: 100%;
    margin: 0.25rem 0;
  }
  
  .match-controls {
    flex-direction: column;
    align-items: stretch;
    gap: 1rem;
  }
}

@media (max-width: 480px) {
  .scoreboard {
    padding: 1rem;
  }
  
  .header h1 {
    font-size: 1.25rem;
  }
  
  .logo {
    font-size: 2rem;
  }
  
  .match-setup,
  .match-info {
    padding: 1rem;
  }
  
  .team {
    padding: 1.25rem;
  }
  
  .score {
    font-size: 3rem;
  }
  
  .vs {
    font-size: 2rem;
  }
  
  .game-score {
    width: 40px;
    height: 40px;
    font-size: 0.875rem;
  }
  
  .btn {
    padding: 0.875rem 1.5rem;
    font-size: 0.875rem;
  }
}
</style>