<template>
  <div id="app" :class="theme">
    <!-- API Key Modal -->
    <div v-if="showApiModal" class="modal-backdrop">
      <div class="modal">
        <div class="modal-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
        </div>
        <h2>Enter API Key</h2>
        <p>Your Anthropic API key is stored only in your browser.</p>
        <input v-model="apiKeyInput" type="password" placeholder="sk-ant-..." @keyup.enter="saveApiKey" />
        <button class="btn-primary" @click="saveApiKey">Continue</button>
      </div>
    </div>

    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="sidebar-logo">
        <span class="logo-mark">FC</span>
        <span class="logo-text">FlashAI</span>
      </div>
      <nav class="sidebar-nav">
        <button :class="['nav-item', { active: view === 'home' }]" @click="view = 'home'">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9,22 9,12 15,12 15,22"/></svg>
          Home
        </button>
        <button :class="['nav-item', { active: view === 'generate' }]" @click="view = 'generate'">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/></svg>
          Generate
        </button>
        <div class="nav-section-label">My Decks</div>
        <button
          v-for="deck in decks" :key="deck.id"
          :class="['nav-item', 'deck-item', { active: activeDeckId === deck.id && (view === 'deck' || view === 'review') }]"
          @click="openDeck(deck.id)"
        >
          <span class="deck-dot" :style="{ background: deck.color }"></span>
          <span class="deck-nav-name">{{ deck.name }}</span>
          <span class="deck-due-badge" v-if="getDueCount(deck.id) > 0">{{ getDueCount(deck.id) }}</span>
        </button>
        <div v-if="decks.length === 0" class="nav-empty">No decks yet</div>
      </nav>
      <div class="sidebar-footer">
        <button class="theme-toggle" @click="toggleTheme">
          <svg v-if="theme === 'dark'" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="5"/><path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"/></svg>
          <svg v-else width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
          {{ theme === 'dark' ? 'Light mode' : 'Dark mode' }}
        </button>
        <button class="theme-toggle" @click="showApiModal = true">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
          API Key
        </button>
      </div>
    </aside>

    <!-- Main -->
    <main class="main">

      <!-- HOME VIEW -->
      <div v-if="view === 'home'" class="view-home">
        <div class="home-header">
          <h1>Good {{ timeOfDay }}<span class="accent">.</span></h1>
          <p class="home-sub">{{ totalDue }} card{{ totalDue !== 1 ? 's' : '' }} due for review across {{ decks.length }} deck{{ decks.length !== 1 ? 's' : '' }}</p>
        </div>
        <div class="stats-row">
          <div class="stat-card">
            <div class="stat-num">{{ totalCards }}</div>
            <div class="stat-label">Total cards</div>
          </div>
          <div class="stat-card">
            <div class="stat-num accent-text">{{ totalDue }}</div>
            <div class="stat-label">Due today</div>
          </div>
          <div class="stat-card">
            <div class="stat-num">{{ decks.length }}</div>
            <div class="stat-label">Decks</div>
          </div>
        </div>
        <div class="deck-grid" v-if="decks.length > 0">
          <div v-for="deck in decks" :key="deck.id" class="deck-card" @click="openDeck(deck.id)">
            <div class="deck-card-color" :style="{ background: deck.color }"></div>
            <div class="deck-card-body">
              <div class="deck-card-name">{{ deck.name }}</div>
              <div class="deck-card-meta">{{ deck.cards.length }} cards</div>
              <div class="deck-card-due" v-if="getDueCount(deck.id) > 0">
                {{ getDueCount(deck.id) }} due
              </div>
              <div class="deck-card-due done" v-else>Up to date</div>
            </div>
            <button class="deck-delete" @click.stop="deleteDeck(deck.id)">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6"/><path d="M10 11v6M14 11v6"/><path d="M9 6V4h6v2"/></svg>
            </button>
          </div>
        </div>
        <div v-else class="home-empty">
          <p>No decks yet. <button class="link-btn" @click="view = 'generate'">Generate your first deck →</button></p>
        </div>
      </div>

      <!-- GENERATE VIEW -->
      <div v-if="view === 'generate'" class="view-generate">
        <div class="page-header">
          <h2>Generate flashcards</h2>
          <p>Paste any text — notes, articles, docs — and AI will create Q&A cards.</p>
        </div>
        <div class="gen-form">
          <div class="form-row">
            <label>Deck name</label>
            <input v-model="newDeckName" placeholder="e.g. Biology Chapter 3" class="input-field" />
          </div>
          <div class="form-row">
            <label>Number of cards</label>
            <div class="count-row">
              <input type="range" min="3" max="20" v-model.number="cardCount" class="range-slider" />
              <span class="count-val">{{ cardCount }}</span>
            </div>
          </div>
          <div class="form-row">
            <label>Source text</label>
            <textarea v-model="sourceText" placeholder="Paste your notes, textbook excerpt, or any content here..." class="textarea-field" rows="9"></textarea>
          </div>
          <div class="form-actions">
            <button class="btn-primary" @click="generate" :disabled="generating || !sourceText.trim()">
              <span v-if="generating" class="spinner"></span>
              {{ generating ? 'Generating...' : 'Generate cards' }}
            </button>
          </div>
          <div v-if="genError" class="error-msg">{{ genError }}</div>
        </div>

        <!-- Preview -->
        <div v-if="previewCards.length > 0" class="preview-section">
          <div class="preview-header">
            <h3>Preview — {{ previewCards.length }} cards generated</h3>
            <button class="btn-primary" @click="savePreview">Save deck</button>
          </div>
          <div class="preview-list">
            <div v-for="(card, i) in previewCards" :key="i" class="preview-card">
              <div class="preview-q"><span class="preview-label">Q</span>{{ card.question }}</div>
              <div class="preview-a"><span class="preview-label ans">A</span>{{ card.answer }}</div>
            </div>
          </div>
        </div>
      </div>

      <!-- DECK VIEW -->
      <div v-if="view === 'deck' && activeDeck" class="view-deck">
        <div class="page-header deck-page-header">
          <div>
            <h2>{{ activeDeck.name }}</h2>
            <p>{{ activeDeck.cards.length }} cards · {{ getDueCount(activeDeck.id) }} due today</p>
          </div>
          <button class="btn-primary" @click="startReview" :disabled="getDueCount(activeDeck.id) === 0">
            Study now ({{ getDueCount(activeDeck.id) }})
          </button>
        </div>
        <div class="cards-list">
          <div v-for="card in activeDeck.cards" :key="card.id" class="card-row">
            <div class="card-row-q">{{ card.question }}</div>
            <div class="card-row-a">{{ card.answer }}</div>
            <div class="card-row-meta">
              <span :class="['card-ease', easeClass(card.easeFactor)]">{{ card.easeFactor.toFixed(1) }}</span>
              <span class="card-interval">{{ card.interval }}d</span>
            </div>
          </div>
        </div>
      </div>

      <!-- REVIEW VIEW -->
      <div v-if="view === 'review'" class="view-review">
        <div v-if="reviewQueue.length > 0">
          <div class="review-progress">
            <div class="progress-bar">
              <div class="progress-fill" :style="{ width: reviewProgress + '%' }"></div>
            </div>
            <span class="progress-label">{{ reviewTotal - reviewQueue.length + (reviewFlipped ? 0 : 0) }} / {{ reviewTotal }}</span>
          </div>

          <div class="flashcard-wrap">
            <div :class="['flashcard', { flipped: reviewFlipped }]" @click="reviewFlipped = true">
              <div class="flashcard-front">
                <div class="card-side-label">Question</div>
                <div class="card-content">{{ reviewQueue[0].question }}</div>
                <div class="card-tap-hint" v-if="!reviewFlipped">Tap to reveal answer</div>
              </div>
              <div class="flashcard-back">
                <div class="card-side-label">Answer</div>
                <div class="card-content">{{ reviewQueue[0].answer }}</div>
              </div>
            </div>
          </div>

          <div v-if="reviewFlipped" class="rating-row">
            <button class="rate-btn rate-1" @click="rate(1)">
              <span class="rate-icon">✕</span>
              <span class="rate-label">Again</span>
              <span class="rate-sub">&lt; 1d</span>
            </button>
            <button class="rate-btn rate-3" @click="rate(3)">
              <span class="rate-icon">~</span>
              <span class="rate-label">Hard</span>
              <span class="rate-sub">{{ reviewQueue[0].interval }}d</span>
            </button>
            <button class="rate-btn rate-4" @click="rate(4)">
              <span class="rate-icon">✓</span>
              <span class="rate-label">Good</span>
              <span class="rate-sub">{{ Math.round(reviewQueue[0].interval * reviewQueue[0].easeFactor) }}d</span>
            </button>
            <button class="rate-btn rate-5" @click="rate(5)">
              <span class="rate-icon">★</span>
              <span class="rate-label">Easy</span>
              <span class="rate-sub">{{ Math.round(reviewQueue[0].interval * reviewQueue[0].easeFactor * 1.3) }}d</span>
            </button>
          </div>
        </div>

        <div v-else class="review-done">
          <div class="done-icon">✓</div>
          <h2>Session complete!</h2>
          <p>You reviewed {{ reviewTotal }} card{{ reviewTotal !== 1 ? 's' : '' }}. Great work.</p>
          <button class="btn-primary" @click="view = 'deck'">Back to deck</button>
        </div>
      </div>

    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// ── Theme ──────────────────────────────────────────────────────────────────
const theme = ref(localStorage.getItem('fc-theme') || 'dark')
function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
  localStorage.setItem('fc-theme', theme.value)
}

// ── API Key ────────────────────────────────────────────────────────────────
const apiKey = ref(localStorage.getItem('fc-api-key') || '')
const apiKeyInput = ref('')
const showApiModal = ref(!apiKey.value)

function saveApiKey() {
  if (!apiKeyInput.value.trim()) return
  apiKey.value = apiKeyInput.value.trim()
  localStorage.setItem('fc-api-key', apiKey.value)
  showApiModal.value = false
}

// ── SM-2 Algorithm ─────────────────────────────────────────────────────────
function sm2(card, quality) {
  let { easeFactor, interval, repetitions } = card
  if (quality < 3) {
    repetitions = 0
    interval = 1
  } else {
    if (repetitions === 0) interval = 1
    else if (repetitions === 1) interval = 6
    else interval = Math.round(interval * easeFactor)
    repetitions += 1
  }
  easeFactor = Math.max(1.3, easeFactor + 0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
  const nextReview = new Date()
  nextReview.setDate(nextReview.getDate() + interval)
  return { easeFactor, interval, repetitions, nextReview: nextReview.toISOString() }
}

function isDue(card) {
  return new Date(card.nextReview) <= new Date()
}

// ── Decks Store ────────────────────────────────────────────────────────────
const COLORS = ['#7C6AF7','#22C9A0','#F97066','#F5A623','#4A9EFF','#E879AE','#34D399']
const decks = ref(JSON.parse(localStorage.getItem('fc-decks') || '[]'))

function saveDecks() {
  localStorage.setItem('fc-decks', JSON.stringify(decks.value))
}

function addDeck(name, cards) {
  const color = COLORS[decks.value.length % COLORS.length]
  decks.value.push({
    id: Date.now(),
    name: name || 'Untitled deck',
    color,
    cards: cards.map((c, i) => ({
      id: i,
      question: c.question,
      answer: c.answer,
      easeFactor: 2.5,
      interval: 1,
      repetitions: 0,
      nextReview: new Date().toISOString()
    }))
  })
  saveDecks()
}

function deleteDeck(id) {
  decks.value = decks.value.filter(d => d.id !== id)
  saveDecks()
  if (activeDeckId.value === id) view.value = 'home'
}

function getDueCount(deckId) {
  const deck = decks.value.find(d => d.id === deckId)
  return deck ? deck.cards.filter(isDue).length : 0
}

const totalCards = computed(() => decks.value.reduce((s, d) => s + d.cards.length, 0))
const totalDue = computed(() => decks.value.reduce((s, d) => s + getDueCount(d.id), 0))

// ── Views ──────────────────────────────────────────────────────────────────
const view = ref('home')
const activeDeckId = ref(null)
const activeDeck = computed(() => decks.value.find(d => d.id === activeDeckId.value))

function openDeck(id) {
  activeDeckId.value = id
  view.value = 'deck'
}

// ── Generate ───────────────────────────────────────────────────────────────
const newDeckName = ref('')
const sourceText = ref('')
const cardCount = ref(8)
const generating = ref(false)
const genError = ref('')
const previewCards = ref([])

async function generate() {
  if (!sourceText.value.trim()) {
    genError.value = "Please enter some text"
    return
  }

  generating.value = true
  genError.value = ""
  previewCards.value = []

  try {
    const sentences = sourceText.value
      .split(".")
      .map(s => s.trim())
      .filter(s => s.length > 5)

    const cards = sentences.slice(0, cardCount.value).map((s, i) => {
      return {
        question: "What is: " + s.split(" ").slice(0, 5).join(" ") + "...?",
        answer: s
      }
    })

    previewCards.value = cards

  } catch (e) {
    genError.value = "Error generating cards"
  } finally {
    generating.value = false
  }
}

function savePreview() {
  addDeck(newDeckName.value, previewCards.value)
  previewCards.value = []
  newDeckName.value = ''
  sourceText.value = ''
  view.value = 'home'
}

// ── Review ─────────────────────────────────────────────────────────────────
const reviewQueue = ref([])
const reviewTotal = ref(0)
const reviewFlipped = ref(false)
const reviewProgress = computed(() =>
  reviewTotal.value ? ((reviewTotal.value - reviewQueue.value.length) / reviewTotal.value) * 100 : 0
)

function startReview() {
  const due = activeDeck.value.cards.filter(isDue)
  reviewQueue.value = [...due]
  reviewTotal.value = due.length
  reviewFlipped.value = false
  view.value = 'review'
}

function rate(quality) {
  const card = reviewQueue.value[0]
  const deck = decks.value.find(d => d.id === activeDeckId.value)
  const idx = deck.cards.findIndex(c => c.id === card.id)
  if (idx !== -1) Object.assign(deck.cards[idx], sm2(card, quality))
  saveDecks()
  reviewQueue.value.shift()
  reviewFlipped.value = false
}

// ── Helpers ────────────────────────────────────────────────────────────────
const timeOfDay = computed(() => {
  const h = new Date().getHours()
  return h < 12 ? 'morning' : h < 17 ? 'afternoon' : 'evening'
})
function easeClass(ef) {
  if (ef >= 2.5) return 'ease-high'
  if (ef >= 1.8) return 'ease-mid'
  return 'ease-low'
}
</script>
<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap');

* { box-sizing: border-box; margin: 0; padding: 0; }

/* ── Variables ── */
#app.dark {
  --bg: #0e0e10;
  --bg2: #17171a;
  --bg3: #1e1e22;
  --border: rgba(255,255,255,0.07);
  --border2: rgba(255,255,255,0.12);
  --text: #e8e8ec;
  --text2: #888896;
  --text3: #555560;
  --accent: #7C6AF7;
  --accent2: #a89ef9;
  --success: #22C9A0;
  --danger: #F97066;
  --warning: #F5A623;
}
#app.light {
  --bg: #f5f5f7;
  --bg2: #ffffff;
  --bg3: #ebebef;
  --border: rgba(0,0,0,0.07);
  --border2: rgba(0,0,0,0.13);
  --text: #18181c;
  --text2: #666670;
  --text3: #aaaabc;
  --accent: #6355e8;
  --accent2: #8275f0;
  --success: #0fa87c;
  --danger: #e84a3f;
  --warning: #c97f00;
}

#app {
  font-family: 'Sora', sans-serif;
  display: flex;
  height: 100vh;
  background: var(--bg);
  color: var(--text);
  overflow: hidden;
}

/* ── Sidebar ── */
.sidebar {
  width: 220px;
  min-width: 220px;
  background: var(--bg2);
  border-right: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  padding: 0;
  overflow-y: auto;
}
.sidebar-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 20px 18px 16px;
  border-bottom: 1px solid var(--border);
}
.logo-mark {
  background: var(--accent);
  color: #fff;
  font-size: 12px;
  font-weight: 600;
  width: 28px;
  height: 28px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  letter-spacing: 0.03em;
}
.logo-text {
  font-size: 15px;
  font-weight: 600;
  letter-spacing: -0.02em;
}
.sidebar-nav {
  flex: 1;
  padding: 10px 8px;
}
.nav-item {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 8px 10px;
  border-radius: 8px;
  border: none;
  background: none;
  color: var(--text2);
  font-size: 13px;
  font-family: 'Sora', sans-serif;
  font-weight: 400;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
  text-align: left;
}
.nav-item:hover { background: var(--bg3); color: var(--text); }
.nav-item.active { background: var(--bg3); color: var(--text); font-weight: 500; }
.nav-section-label {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text3);
  padding: 14px 10px 5px;
}
.deck-item { position: relative; }
.deck-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}
.deck-nav-name {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.deck-due-badge {
  background: var(--accent);
  color: #fff;
  font-size: 10px;
  font-weight: 600;
  padding: 1px 6px;
  border-radius: 10px;
  margin-left: auto;
}
.nav-empty {
  font-size: 12px;
  color: var(--text3);
  padding: 8px 10px;
}
.sidebar-footer {
  padding: 10px 8px 14px;
  border-top: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.theme-toggle {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 7px 10px;
  background: none;
  border: none;
  color: var(--text3);
  font-size: 12px;
  font-family: 'Sora', sans-serif;
  cursor: pointer;
  border-radius: 7px;
  transition: background 0.15s, color 0.15s;
}
.theme-toggle:hover { background: var(--bg3); color: var(--text2); }

/* ── Main ── */
.main {
  flex: 1;
  overflow-y: auto;
  padding: 36px 44px;
}

/* ── Home ── */
.view-home { max-width: 720px; }
.home-header { margin-bottom: 28px; }
.home-header h1 {
  font-size: 32px;
  font-weight: 600;
  letter-spacing: -0.04em;
  line-height: 1.1;
  margin-bottom: 6px;
}
.accent { color: var(--accent); }
.accent-text { color: var(--accent); }
.home-sub { font-size: 14px; color: var(--text2); }
.stats-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-bottom: 28px;
}
.stat-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 18px 20px;
}
.stat-num {
  font-size: 28px;
  font-weight: 600;
  letter-spacing: -0.04em;
  font-family: 'JetBrains Mono', monospace;
}
.stat-label { font-size: 12px; color: var(--text2); margin-top: 4px; }
.deck-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 12px;
}
.deck-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: border-color 0.15s, transform 0.12s;
  position: relative;
}
.deck-card:hover { border-color: var(--border2); transform: translateY(-2px); }
.deck-card-color { height: 5px; }
.deck-card-body { padding: 14px 16px 16px; }
.deck-card-name { font-size: 14px; font-weight: 500; margin-bottom: 4px; }
.deck-card-meta { font-size: 12px; color: var(--text2); margin-bottom: 8px; }
.deck-card-due { font-size: 11px; font-weight: 600; color: var(--warning); }
.deck-card-due.done { color: var(--success); }
.deck-delete {
  position: absolute;
  top: 12px;
  right: 12px;
  background: none;
  border: none;
  color: var(--text3);
  cursor: pointer;
  padding: 4px;
  border-radius: 5px;
  opacity: 0;
  transition: opacity 0.15s;
}
.deck-card:hover .deck-delete { opacity: 1; }
.deck-delete:hover { color: var(--danger); }
.home-empty { color: var(--text2); font-size: 14px; padding: 20px 0; }
.link-btn {
  background: none;
  border: none;
  color: var(--accent);
  font-size: 14px;
  font-family: 'Sora', sans-serif;
  cursor: pointer;
}

/* ── Generate ── */
.view-generate { max-width: 640px; }
.page-header { margin-bottom: 28px; }
.page-header h2 {
  font-size: 24px;
  font-weight: 600;
  letter-spacing: -0.03em;
  margin-bottom: 5px;
}
.page-header p { font-size: 14px; color: var(--text2); }
.gen-form {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.form-row { display: flex; flex-direction: column; gap: 7px; }
.form-row label { font-size: 12px; font-weight: 500; color: var(--text2); letter-spacing: 0.02em; }
.input-field, .textarea-field {
  background: var(--bg3);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 10px 12px;
  color: var(--text);
  font-size: 14px;
  font-family: 'Sora', sans-serif;
  outline: none;
  transition: border-color 0.15s;
  width: 100%;
  resize: vertical;
}
.input-field:focus, .textarea-field:focus { border-color: var(--accent); }
.count-row { display: flex; align-items: center; gap: 14px; }
.range-slider {
  flex: 1;
  accent-color: var(--accent);
  height: 4px;
  cursor: pointer;
}
.count-val {
  font-size: 15px;
  font-weight: 600;
  font-family: 'JetBrains Mono', monospace;
  color: var(--accent);
  min-width: 24px;
  text-align: center;
}
.form-actions { display: flex; justify-content: flex-end; }
.btn-primary {
  background: var(--accent);
  color: #fff;
  border: none;
  border-radius: 8px;
  padding: 10px 20px;
  font-size: 14px;
  font-family: 'Sora', sans-serif;
  font-weight: 500;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: opacity 0.15s;
}
.btn-primary:hover:not(:disabled) { opacity: 0.88; }
.btn-primary:disabled { opacity: 0.45; cursor: not-allowed; }
.spinner {
  width: 14px;
  height: 14px;
  border: 2px solid rgba(255,255,255,0.3);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
.error-msg {
  font-size: 13px;
  color: var(--danger);
  padding: 10px 12px;
  background: rgba(249, 112, 102, 0.08);
  border-radius: 7px;
  border: 1px solid rgba(249, 112, 102, 0.2);
}

/* Preview */
.preview-section { margin-top: 28px; }
.preview-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
}
.preview-header h3 { font-size: 15px; font-weight: 500; }
.preview-list { display: flex; flex-direction: column; gap: 8px; }
.preview-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 14px 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.preview-q, .preview-a {
  display: flex;
  gap: 10px;
  font-size: 13px;
  line-height: 1.5;
}
.preview-label {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: var(--accent);
  background: rgba(124, 106, 247, 0.12);
  padding: 2px 7px;
  border-radius: 5px;
  flex-shrink: 0;
  height: fit-content;
  margin-top: 1px;
}
.preview-label.ans { color: var(--success); background: rgba(34, 201, 160, 0.1); }

/* ── Deck ── */
.view-deck { max-width: 720px; }
.deck-page-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 12px;
}
.cards-list { display: flex; flex-direction: column; gap: 6px; margin-top: 20px; }
.card-row {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 9px;
  padding: 12px 16px;
  display: grid;
  grid-template-columns: 1fr 1fr auto;
  gap: 12px;
  align-items: center;
  font-size: 13px;
}
.card-row-q { color: var(--text); }
.card-row-a { color: var(--text2); }
.card-row-meta { display: flex; gap: 8px; align-items: center; justify-content: flex-end; }
.card-ease {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 500;
  padding: 2px 7px;
  border-radius: 5px;
}
.ease-high { background: rgba(34,201,160,0.12); color: var(--success); }
.ease-mid  { background: rgba(245,166,35,0.12);  color: var(--warning); }
.ease-low  { background: rgba(249,112,102,0.12); color: var(--danger); }
.card-interval { font-size: 11px; color: var(--text3); }

/* ── Review ── */
.view-review {
  display: flex;
  flex-direction: column;
  align-items: center;
  max-width: 580px;
  margin: 0 auto;
}
.review-progress {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 36px;
}
.progress-bar {
  flex: 1;
  height: 4px;
  background: var(--bg3);
  border-radius: 4px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: var(--accent);
  border-radius: 4px;
  transition: width 0.4s ease;
}
.progress-label { font-size: 12px; color: var(--text2); white-space: nowrap; font-family: 'JetBrains Mono', monospace; }

.flashcard-wrap {
  width: 100%;
  perspective: 1000px;
  margin-bottom: 28px;
}
.flashcard {
  width: 100%;
  min-height: 240px;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
}
.flashcard.flipped { transform: rotateX(180deg); }
.flashcard-front, .flashcard-back {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 32px 36px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.flashcard-back { transform: rotateX(180deg); border-color: var(--accent); }
.card-side-label {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text3);
  margin-bottom: 16px;
}
.flashcard-back .card-side-label { color: var(--accent2); }
.card-content { font-size: 17px; line-height: 1.6; color: var(--text); }
.card-tap-hint {
  margin-top: 20px;
  font-size: 12px;
  color: var(--text3);
}

.rating-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  width: 100%;
}
.rate-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  padding: 12px 8px;
  border: 1px solid var(--border);
  border-radius: 10px;
  background: var(--bg2);
  cursor: pointer;
  transition: border-color 0.15s, transform 0.1s;
  font-family: 'Sora', sans-serif;
}
.rate-btn:hover { transform: translateY(-2px); }
.rate-icon { font-size: 16px; }
.rate-label { font-size: 12px; font-weight: 500; color: var(--text); }
.rate-sub { font-size: 10px; color: var(--text3); font-family: 'JetBrains Mono', monospace; }
.rate-1 { border-color: rgba(249,112,102,0.3); }
.rate-1:hover { border-color: var(--danger); background: rgba(249,112,102,0.06); }
.rate-1 .rate-icon { color: var(--danger); }
.rate-3 { border-color: rgba(245,166,35,0.3); }
.rate-3:hover { border-color: var(--warning); background: rgba(245,166,35,0.06); }
.rate-3 .rate-icon { color: var(--warning); }
.rate-4 { border-color: rgba(34,201,160,0.3); }
.rate-4:hover { border-color: var(--success); background: rgba(34,201,160,0.06); }
.rate-4 .rate-icon { color: var(--success); }
.rate-5 { border-color: rgba(124,106,247,0.3); }
.rate-5:hover { border-color: var(--accent); background: rgba(124,106,247,0.06); }
.rate-5 .rate-icon { color: var(--accent); }

.review-done {
  text-align: center;
  padding: 60px 20px;
}
.done-icon {
  font-size: 40px;
  color: var(--success);
  margin-bottom: 16px;
}
.review-done h2 { font-size: 24px; font-weight: 600; margin-bottom: 8px; }
.review-done p { font-size: 14px; color: var(--text2); margin-bottom: 24px; }

/* ── Modal ── */
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
}
.modal {
  background: var(--bg2);
  border: 1px solid var(--border2);
  border-radius: 16px;
  padding: 32px;
  width: 360px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  align-items: center;
  text-align: center;
}
.modal-icon {
  width: 52px;
  height: 52px;
  background: rgba(124,106,247,0.1);
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent);
}
.modal h2 { font-size: 18px; font-weight: 600; }
.modal p { font-size: 13px; color: var(--text2); }
.modal .input-field { width: 100%; }
.modal .btn-primary { width: 100%; justify-content: center; }

/* ── Scrollbar ── */
::-webkit-scrollbar { width: 5px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border2); border-radius: 4px; }
</style>
