<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import { useGameHistoryStore } from '../stores/gameHistory'
import { useGameSessionStore } from '../stores/gameSession'

const historyStore = useGameHistoryStore()
const sessionStore = useGameSessionStore()
const router = useRouter()

const lastFiveGames = computed(() => historyStore.lastFiveGames)
const topPlayers = computed(() => historyStore.topPlayers)

function formatDate(dateString) {
  if (!dateString) return ''
  const date = new Date(dateString)
  return date.toLocaleDateString() + ' ' + date.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
}

function quickStart(game) {
  const template = game.template
  const players = game.players.map(p => ({ id: p.id, name: p.name }))
  sessionStore.startGame(template, players)
  router.push('/play')
}

function viewResults(game) {
  router.push({ name: 'summary', params: { id: game.id } })
}

function resumeGame(game) {
  sessionStore.resumeGame(game)
  router.push('/play')
}
</script>

<template>
  <div class="dashboard">
    <h1>Score Sheet</h1>
    
    <div v-if="sessionStore.activeGame" class="active-game-banner">
      <p>You have an active game: <strong>{{ sessionStore.activeGame.template.name }}</strong></p>
      <RouterLink to="/play" class="btn-resume">Resume Game</RouterLink>
    </div>

    <section v-if="lastFiveGames.length > 0" class="dashboard-section">
      <div class="section-header">
        <h2>Recent Games</h2>
        <div class="header-links">
          <RouterLink to="/play" class="header-link">Start New Game</RouterLink>
          <span class="separator">|</span>
          <RouterLink to="/history" class="header-link">View Full History</RouterLink>
        </div>
      </div>
      <div class="games-list">
        <div v-for="game in lastFiveGames" :key="game.id" class="game-card">
          <div
            class="game-info"
            :class="{ clickable: game.isFinished }"
            @click="game.isFinished && viewResults(game)"
          >
            <h3>
              {{ game.template.name }}
              <span v-if="!game.isFinished" class="in-progress-badge">In Progress</span>
            </h3>
            <p class="game-date">{{ formatDate(game.endTime || game.lastPlayedTime || game.startTime) }}</p>
            <p v-if="game.winner" class="game-winner">
              Winner: <strong>{{ game.winner.name }}</strong> ({{ game.winner.totalScore }})
            </p>
            <span v-if="game.isFinished" class="results-link">View results ›</span>
          </div>
          <button v-if="game.isFinished" @click="quickStart(game)" class="btn-quick-start">
            Replay
          </button>
          <button v-else @click="resumeGame(game)" class="btn-quick-start btn-resume-card">
            Resume
          </button>
        </div>
      </div>
    </section>

    <div class="dashboard-grid">
      <section v-if="topPlayers.length > 0" class="dashboard-section">
        <div class="section-header">
          <h2>Top Players</h2>
          <div class="header-links">
            <RouterLink to="/players" class="header-link">Add New Player</RouterLink>
            <span class="separator">|</span>
            <RouterLink to="/players" class="header-link">View List</RouterLink>
          </div>
        </div>
        <ul class="stats-list">
          <li v-for="player in topPlayers" :key="player.name">
            <span class="player-name">{{ player.name }}</span>
            <span class="player-count">{{ player.count }} games</span>
          </li>
        </ul>
      </section>

      <section class="dashboard-section quick-actions">
        <h2>Quick Actions</h2>
        <div class="action-buttons">
          <RouterLink to="/play" class="action-btn">Start New Game</RouterLink>
          <RouterLink to="/players" class="action-btn secondary">Manage Players</RouterLink>
          <RouterLink to="/game-templates" class="action-btn secondary">Game Templates</RouterLink>
        </div>
      </section>
    </div>

    <div v-if="lastFiveGames.length === 0" class="welcome-message">
      <p>Welcome! Start your first game to see your history and stats here.</p>
      <RouterLink to="/play" class="btn-start">Get Started</RouterLink>
    </div>

    <footer class="dashboard-footer">
      <p>Created by</p>
      <img src="../assets/wynsome-creations@100h.png" alt="Wynsome Creations Logo" class="wynsome-logo" />
    </footer>
  </div>
</template>

<style scoped>
.dashboard {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.active-game-banner {
  background-color: var(--color-primary);
  color: white;
  padding: 1rem;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.btn-resume {
  background-color: white;
  color: var(--color-primary);
  padding: 0.5rem 1rem;
  border-radius: 4px;
  text-decoration: none;
  font-weight: bold;
}

.dashboard-section h2 {
  margin: 0;
  font-size: 1.5rem;
  color: var(--color-dark);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 1rem;
  border-bottom: 1px solid var(--color-border);
  padding-bottom: 0.5rem;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.header-link {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--color-secondary);
}

.header-links {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.separator {
  color: var(--color-border);
  font-size: 0.8rem;
}

.games-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.game-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  background-color: var(--color-gray-light);
  border-radius: 8px;
  border: 1px solid var(--color-border);
}

.game-info h3 {
  margin: 0;
  font-size: 1.2rem;
  color: var(--color-dark);
}

.game-date {
  font-size: 0.85rem;
  color: var(--color-gray);
  margin: 0.25rem 0;
}

.game-winner {
  margin: 0.5rem 0 0 0;
}

.btn-quick-start {
  background-color: #e9ecef;
  border: 1px solid #ced4da;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
}

.btn-quick-start.btn-resume-card {
  background-color: var(--color-primary);
  border-color: var(--color-primary);
  color: white;
}

.game-info.clickable {
  cursor: pointer;
}

.results-link {
  display: inline-block;
  margin-top: 0.35rem;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--color-secondary);
}

.in-progress-badge {
  display: inline-block;
  margin-left: 0.5rem;
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  color: white;
  background-color: var(--color-secondary);
  padding: 0.15rem 0.5rem;
  border-radius: 999px;
  vertical-align: middle;
}

.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.stats-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.stats-list li {
  display: flex;
  justify-content: space-between;
  padding: 0.75rem 0;
  border-bottom: 1px solid #f1f3f5;
}

.stats-list li:last-child {
  border-bottom: none;
}

.player-name {
  font-weight: 500;
  color: var(--color-dark);
}

.player-count {
  color: var(--color-gray);
}

.action-buttons {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.action-btn {
  display: block;
  text-align: center;
  padding: 0.8rem;
  background-color: var(--color-primary);
  color: white;
  text-decoration: none;
  border-radius: 6px;
  font-weight: bold;
}

.action-btn.secondary {
  background-color: var(--color-secondary);
}

.welcome-message {
  text-align: center;
  padding: 3rem 1rem;
  background-color: var(--color-gray-light);
  border-radius: 12px;
}

.btn-start {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.75rem 2rem;
  background-color: var(--color-primary);
  color: white;
  text-decoration: none;
  border-radius: 6px;
  font-weight: bold;
}

@media (prefers-color-scheme: dark) {
  .dashboard-section h2, .game-info h3, .player-name {
    color: var(--color-white);
  }
  .game-card, .welcome-message {
    background-color: #2a2a2a;
    border-color: var(--color-gray-dark);
  }
  .game-date, .player-count {
    color: #aaa;
  }
  .btn-quick-start {
    background-color: #333;
    border-color: #555;
    color: white;
  }
  .stats-list li {
    border-bottom-color: var(--color-gray-dark);
  }
  .section-header {
    border-bottom-color: var(--color-gray-dark);
  }
  .separator {
    color: var(--color-gray-dark);
  }
}

.dashboard-footer {
  margin-top: 3rem;
  padding-top: 2rem;
  border-top: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  align-items: center;
  color: var(--color-gray);
  font-size: 0.9rem;

  p {
    padding: 0;
    margin: 0;
    margin-bottom: -1rem;
  }
}

.wynsome-logo {
  height: 100px;
  width: auto;
}

@media (prefers-color-scheme: dark) {
  .dashboard-footer {
    border-top-color: var(--color-gray-dark);
    color: #aaa;
  }
}
</style>
