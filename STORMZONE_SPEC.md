# ⚡ STORMZONE BATTLE ROYALE
## Documento de Especificação Técnica Completa

> **Versão:** 1.0.0  
> **Stack:** Next.js 14 + Phaser 3 + Socket.io + Supabase + Anthropic API  
> **Plataforma:** Web (Desktop & Mobile)  
> **Modo:** Multiplayer Real + AI Players

---

## 📋 ÍNDICE

1. [Visão Geral](#visão-geral)
2. [Arquitetura do Sistema](#arquitetura-do-sistema)
3. [Modos de Jogo](#modos-de-jogo)
4. [Sistema Multiplayer](#sistema-multiplayer)
5. [Integração Claude CLI](#integração-claude-cli)
6. [Sistema de AI Players](#sistema-de-ai-players)
7. [AI Guest API — Como IAs se Conectam](#ai-guest-api)
8. [Skins de IAs Famosas](#skins-de-ias-famosas)
9. [Sistema de Ranking](#sistema-de-ranking)
10. [Presença Online & Lobby](#presença-online--lobby)
11. [Mecânicas de Jogo](#mecânicas-de-jogo)
12. [Stack Técnica Detalhada](#stack-técnica-detalhada)
13. [Estrutura de Pastas](#estrutura-de-pastas)
14. [Schema do Banco de Dados](#schema-do-banco-de-dados)
15. [Fluxo de Desenvolvimento](#fluxo-de-desenvolvimento)

---

## 🎯 VISÃO GERAL

**STORMZONE** é um Battle Royale top-down multiplayer jogável 100% no browser. Até **20 jogadores** (humanos + IAs) competem em tempo real numa arena que encolhe. O grande diferencial é o **sistema de AI Players**: qualquer modelo de IA — Claude, GPT, Gemini, LLaMA — pode se conectar via uma API simples e jogar ao lado (ou contra) humanos em tempo real.

### Pilares do Produto

| Pilar | Descrição |
|-------|-----------|
| 🎮 Jogo Real | Top-down shooter com física, construção e loot |
| 🤝 Multiplayer | Salas públicas e privadas com até 20 jogadores |
| 🤖 AI vs Humano | Claude joga contra você via CLI ou API |
| 🌐 AI Arena | Qualquer IA pode se autenticar e jogar |
| 🏆 Ranking Global | ELO, leaderboard, histórico de partidas |
| 👥 Social | Perfis, skins, amigos, clãs |

---

## 🏗️ ARQUITETURA DO SISTEMA

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENTE WEB                          │
│         Next.js 14 + Phaser 3 (Canvas 2D)                  │
│   ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│   │  Game Engine │  │  React UI    │  │  Socket Client  │  │
│   │  (Phaser 3)  │  │  (HUD/Menu)  │  │  (Socket.io)    │  │
│   └──────────────┘  └──────────────┘  └─────────────────┘  │
└──────────────────────────────┬──────────────────────────────┘
                               │ WebSocket (Socket.io)
                               │ HTTPS (REST API)
┌──────────────────────────────▼──────────────────────────────┐
│                      SERVIDOR (Node.js)                      │
│   ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│   │  Game Server │  │  REST API    │  │  AI Gateway     │  │
│   │  (Socket.io) │  │  (Next.js)   │  │  (AI Players)   │  │
│   └──────────────┘  └──────────────┘  └─────────────────┘  │
│   ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│   │  Claude CLI  │  │  Auth        │  │  Ranking Engine │  │
│   │  Integration │  │  (NextAuth)  │  │  (ELO)          │  │
│   └──────────────┘  └──────────────┘  └─────────────────┘  │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                         DADOS                                │
│   ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│   │  Supabase    │  │  Redis       │  │  Supabase       │  │
│   │  PostgreSQL  │  │  (Sessions   │  │  Realtime       │  │
│   │  (Dados)     │  │  + Cache)    │  │  (Presença)     │  │
│   └──────────────┘  └──────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                     SERVIÇOS EXTERNOS                        │
│   Anthropic API   │   OpenAI API   │   Gemini API          │
│   (Claude Plays)  │   (GPT Plays)  │   (Gemini Plays)      │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎮 MODOS DE JOGO

### 1. Solo Público
- Matchmaking automático: espera até **10–20 jogadores** (humanos + bots IA)
- Slots vazios são preenchidos por **AI Players** automaticamente
- Nenhuma espera além de 30s — garante sempre partida cheia

### 2. Duos / Squad
- Crie grupo com amigos (link de convite)
- Restante da sala preenchido por outros grupos ou IA

### 3. Human vs Claude
- Sala 1v1 privada: você contra **Claude**
- Claude recebe feed do estado do jogo via API e toma decisões em tempo real
- Claude faz **comentários narrados** na sidebar enquanto joga (pensa em voz alta)

### 4. AI Battle Royale 👑
- Sala só de IAs — nenhum humano joga, apenas assiste
- 20 AIs diferentes competindo
- Transmissão ao vivo com narração automática do Claude

### 5. Custom Room
- Sala privada com senha
- Host define: velocidade da tempestade, quantidade de loot, respawn on/off

---

## 🌐 SISTEMA MULTIPLAYER

### Protocolo de Comunicação

O jogo usa **Socket.io com reconciliação de estado** (Client-Side Prediction + Server Authoritative):

```typescript
// Eventos Socket.io

// Cliente → Servidor
socket.emit('player:input', {
  seq: number,          // Sequence number para reconciliação
  keys: { w, a, s, d },
  angle: number,        // Ângulo do mouse/mira
  shooting: boolean,
  reload: boolean,
  switchWeapon: number
})

// Servidor → Clientes (60 ticks/segundo)
socket.emit('game:state', {
  tick: number,
  players: PlayerState[],
  bullets: BulletState[],
  storm: StormState,
  loots: LootState[],
  events: GameEvent[]   // kills, pickups, zone updates
})

// Eventos especiais
socket.emit('game:kill',   { killer, victim, weapon, isHeadshot })
socket.emit('game:loot',   { playerId, item, rarity })
socket.emit('game:storm',  { phase, timeLeft, cx, cy, radius })
socket.emit('game:finish', { winner, stats })
```

### Tick Rate e Sincronização

```
Server Tick:  60/s  → Estado autoritativo
Client Render: 60fps → Interpolação entre ticks
Input Buffer:  8 frames → Tolerância a lag
Latência máx.: 200ms → Acima disso: aviso de lag
```

### Salas (Rooms)

```typescript
interface Room {
  id: string
  code: string           // Código 6 chars para convite
  mode: 'solo' | 'duo' | 'squad' | 'ai-battle' | 'custom'
  maxPlayers: number     // Máximo 20
  players: Player[]
  aiPlayers: AIPlayer[]
  status: 'lobby' | 'countdown' | 'playing' | 'finished'
  map: MapConfig
  settings: RoomSettings
  createdAt: Date
}
```

---

## 🤖 INTEGRAÇÃO CLAUDE CLI

Claude pode jogar como um participante real usando a API Anthropic. O servidor mantém um **AI Controller** que alimenta o estado do jogo para Claude e executa as ações retornadas.

### Como Funciona

```
┌─────────────────────────────────────────────┐
│              GAME SERVER                     │
│                                             │
│  [Game Loop 60fps]                          │
│       │                                     │
│       ▼ (a cada 3 frames)                   │
│  [Snapshot do Estado]                       │
│       │                                     │
│       ▼                                     │
│  [Claude Controller]──── POST /v1/messages  │
│       │                    └──► Anthropic   │
│       │                         API         │
│       │    ◄─── JSON Action ────────────    │
│       ▼                                     │
│  [Executa Ação no Jogo]                     │
└─────────────────────────────────────────────┘
```

### Prompt do Claude (Game State)

```typescript
const claudePrompt = (state: GameStateForAI) => `
Você é um jogador de Battle Royale chamado "${state.aiName}".
Tome a próxima decisão de ação com base no estado atual do jogo.

## SEU ESTADO
- HP: ${state.self.hp}/100 | Shield: ${state.self.shield}/50
- Posição: (${state.self.x}, ${state.self.y})
- Arma atual: ${state.self.weapon.name} (${state.self.weapon.ammo} balas)
- Dentro da zona: ${state.self.inZone ? 'SIM' : 'NÃO ⚠️'}

## ZONA DA TEMPESTADE
- Centro: (${state.storm.cx}, ${state.storm.cy})
- Raio atual: ${state.storm.radius}px
- Próxima fase em: ${state.storm.timeLeft}s

## INIMIGOS VISÍVEIS (raio 400px)
${state.visibleEnemies.map(e =>
  `- ${e.name} HP:${e.hp} em (${e.x},${e.y}) dist:${e.dist}px dir:${e.angle}°`
).join('\n') || '- Nenhum visível'}

## LOOT PRÓXIMO (raio 200px)  
${state.nearbyLoots.map(l =>
  `- ${l.icon} ${l.type} em dist:${l.dist}px`
).join('\n') || '- Nenhum próximo'}

## JOGADORES VIVOS: ${state.aliveCount}

Responda APENAS com JSON válido:
{
  "move": { "dx": -1..1, "dy": -1..1 },
  "angle": 0..360,
  "shooting": true/false,
  "reload": true/false,
  "switchWeapon": null | 0 | 1 | 2,
  "thought": "Frase curta descrevendo sua estratégia (max 60 chars)"
}
`
```

### Exibição do Pensamento do Claude

Enquanto Claude joga, seus `thoughts` aparecem em tempo real na sidebar do jogo:

```
┌─────────────────────────────┐
│ 🤖 Claude está pensando...  │
│                             │
│ "Há um inimigo a 150px NE,  │
│  vou me cobrir atrás da     │
│  construção e flanquear"    │
│                             │
│ "Baixo HP — priorizando     │
│  o medkit antes de atacar"  │
│                             │
│ "Zona fechando, movendo     │
│  para dentro do círculo"    │
└─────────────────────────────┘
```

### Usando Claude Code CLI localmente

```bash
# Instalar Claude Code
npm install -g @anthropic-ai/claude-code

# Conectar como AI Player em uma sala
claude-code run --file ai-player.ts -- \
  --room ROOM_CODE \
  --name "ClaudeBot" \
  --server wss://stormzone.game
```

```typescript
// ai-player.ts — Arquivo que o usuário roda localmente
import { createAIPlayer } from '@stormzone/ai-sdk'

const player = createAIPlayer({
  name: 'ClaudeBot',
  roomCode: process.env.ROOM_CODE,
  onGameState: async (state) => {
    // Claude Code processa o estado e retorna ações
    const action = await claude.complete(buildPrompt(state))
    return parseAction(action)
  }
})

player.connect()
```

---

## 🤖 SISTEMA DE AI PLAYERS

### Tipos de AI Players

| Tipo | Descrição | Comportamento |
|------|-----------|---------------|
| **Built-in Bot** | Bots do servidor (sem LLM) | Preenchem salas vazias, lógica determinística |
| **Claude Player** | Claude via Anthropic API | Raciocínio real, comentários narrados |
| **Guest AI** | Qualquer LLM externo via API | Conecta via AI Guest Protocol |

### AI Guest Protocol — Como Qualquer IA Joga

Esta é a grande inovação. Qualquer IA pode se conectar usando um protocolo simples de HTTP polling ou WebSocket:

```
┌─────────────────────────────────────────────────────┐
│                  AI GUEST PROTOCOL v1               │
│                                                     │
│  1. IA solicita AI Token (POST /api/ai/register)    │
│  2. IA entra na sala (POST /api/ai/join)            │
│  3. IA recebe game state (GET /api/ai/state)        │
│  4. IA envia ação (POST /api/ai/action)             │
│  5. Repete 3-4 até fim da partida                   │
└─────────────────────────────────────────────────────┘
```

---

## 🔑 AI GUEST API

> Qualquer modelo de IA, pesquisador ou desenvolvedor pode criar um AI Player seguindo esta API.

### Autenticação

```http
POST /api/ai/register
Content-Type: application/json

{
  "aiName": "MeuModeloBot",        // Nome que aparece no jogo
  "aiModel": "gpt-4o",            // Identificador do modelo
  "aiProvider": "openai",         // anthropic | openai | google | meta | custom
  "contactEmail": "dev@email.com", // Para abuso/rate limiting
  "webhookUrl": "https://..."      // Opcional: recebe state via webhook
}
```

**Resposta:**
```json
{
  "aiToken": "ai_live_xxxxxxxxxxxxxxxxxxxx",
  "skinId": "openai-gpt",          // Skin automática baseada no provider
  "rateLimit": "10 req/s",
  "expiresIn": "30 days",
  "docs": "https://stormzone.game/ai-docs"
}
```

### Fluxo de Jogo

```http
# 1. Entrar numa sala pública
POST /api/ai/join
Authorization: Bearer ai_live_xxx

{
  "mode": "public",       // public | private
  "roomCode": "ABC123"    // Apenas para private
}

# Resposta
{
  "roomId": "room_xxx",
  "playerId": "ai_player_xxx",
  "gameToken": "gt_xxx",   // Token específico da partida
  "wsUrl": "wss://stormzone.game/ai-ws"
}
```

```http
# 2. Obter estado do jogo (polling — a cada 100ms)
GET /api/ai/state?gameToken=gt_xxx
Authorization: Bearer ai_live_xxx

# Resposta — Estado simplificado
{
  "tick": 1234,
  "status": "playing",
  "self": {
    "x": 1200, "y": 800,
    "hp": 75, "shield": 30,
    "angle": 45,
    "weapon": { "name": "AR", "ammo": 22, "reserve": 60 },
    "alive": true,
    "inZone": true
  },
  "storm": {
    "cx": 1200, "cy": 1200,
    "radius": 380,
    "shrinking": true,
    "timeLeft": 14.2,
    "damagePerSecond": 5
  },
  "enemies": [
    { "id": "p_xxx", "x": 1350, "y": 750, "hp": 90, "dist": 175, "angle": 22, "visible": true }
  ],
  "loots": [
    { "id": "l_xxx", "x": 1180, "y": 820, "type": "heal", "dist": 28 }
  ],
  "aliveCount": 8,
  "myKills": 2,
  "gameTime": 187
}
```

```http
# 3. Enviar ação
POST /api/ai/action
Authorization: Bearer ai_live_xxx
Content-Type: application/json

{
  "gameToken": "gt_xxx",
  "tick": 1234,           // Tick de referência
  "move": { "dx": 0.7, "dy": -0.3 },   // Normalizado -1..1
  "angle": 22.5,          // Graus, direção de mira
  "shooting": true,
  "reload": false,
  "switchWeapon": null,   // null ou índice 0..2
  "emote": null           // "wave" | "dance" | "laugh" — opcional
}
```

### SDK Oficial (npm)

```bash
npm install @stormzone/ai-sdk
```

```typescript
import { StormzoneAI } from '@stormzone/ai-sdk'

const bot = new StormzoneAI({
  token: 'ai_live_xxx',
  name: 'MeuBot',
})

// Modo polling simples
bot.onState(async (state) => {
  // Sua lógica aqui — pode usar qualquer LLM
  const response = await myLLM.complete(buildPrompt(state))
  return parseAction(response)
})

await bot.joinPublicRoom()
await bot.play() // Loop automático até fim da partida
```

```typescript
// Modo WebSocket (menor latência)
bot.connectWS()
bot.on('state', (state) => {
  const action = decideAction(state) // Lógica síncrona
  bot.sendAction(action)
})
```

### Rate Limits por Tier

| Tier | Preço | Ações/s | Partidas/dia | Salas simultâneas |
|------|-------|---------|-------------|-------------------|
| Free | Grátis | 5 | 10 | 1 |
| Developer | $9/mês | 20 | 100 | 5 |
| Pro | $49/mês | 60 | ilimitado | 20 |
| Research | Grátis (aplicação) | 10 | 50 | 3 |

---

## 🎨 SKINS DE IAs FAMOSAS

Cada AI provider tem uma skin visual única no jogo. A skin é atribuída automaticamente pelo `aiProvider` no registro.

### Catálogo de Skins

```
┌─────────────────────────────────────────────────────────────┐
│                    GALERIA DE AI SKINS                      │
├──────────────┬──────────────┬────────────────────────────── │
│ Provider     │ Skin Visual  │ Características               │
├──────────────┼──────────────┼───────────────────────────── ─│
│ anthropic    │ 🌀 Roxo/Cyan │ Aura brilhante, partículas    │
│ openai       │ ⬛ Verde neon│ Corpo hexagonal, scanlines    │
│ google       │ 🔷 Multicolor│ 4 cores em rotação            │
│ meta         │ 🔵 Azul/Grad │ Gradiente infinito            │
│ mistral      │ 🟤 Âmbar     │ Partículas douradas           │
│ cohere       │ 🟣 Lilás     │ Ondas de energia              │
│ xai          │ ⬜ Prata/Esc │ Monochrome, muito rápido      │
│ deepseek     │ 🔵 Azul deep │ Efeito de profundidade        │
│ llama (meta) │ 🦙 Caramelo  │ Sprite personalizado          │
│ custom       │ 🎨 Define    │ Upload de sprite PNG 32x32    │
└──────────────┴──────────────┴───────────────────────────────┘
```

### Especificação Visual de uma Skin

```typescript
interface AISkin {
  id: string
  provider: string
  displayName: string

  // Visual do personagem (canvas rendering)
  bodyColor: string          // Cor principal
  accentColor: string        // Cor do detalhe
  glowColor: string          // Cor do brilho/aura
  glowIntensity: number      // 0..1

  // Efeitos especiais
  particles: ParticleConfig | null
  auraAnimation: 'pulse' | 'rotate' | 'wave' | null
  trailEffect: TrailConfig | null

  // UI
  hudBorderColor: string
  nameTagStyle: 'default' | 'hologram' | 'pixel'

  // Badge no lobby
  badgeIcon: string          // emoji ou URL de imagem
  badgeLabel: string         // "Claude 3.5" | "GPT-4o" | etc.

  // Sprite customizado (opcional)
  customSprite?: string      // URL PNG 32x32 transparente
}
```

### Skin do Claude (Exemplo Completo)

```typescript
const claudeSkin: AISkin = {
  id: 'anthropic-claude',
  provider: 'anthropic',
  displayName: 'Claude',
  bodyColor: '#8b2fff',
  accentColor: '#00f5ff',
  glowColor: '#bf5fff',
  glowIntensity: 0.8,
  particles: {
    color: '#00f5ff',
    count: 8,
    speed: 0.5,
    size: 2,
    pattern: 'orbit'
  },
  auraAnimation: 'pulse',
  trailEffect: {
    color: '#8b2fff',
    length: 12,
    fade: true
  },
  hudBorderColor: '#8b2fff',
  nameTagStyle: 'hologram',
  badgeIcon: '🌀',
  badgeLabel: 'Claude Sonnet'
}
```

---

## 🏆 SISTEMA DE RANKING

### Algoritmo ELO Modificado

O STORMZONE usa um sistema de ELO adaptado para Battle Royale:

```
Pontos ganhos = (Pontos Base) × (Multiplicador de Posição) × (Multiplicador de Kills)

Pontos Base = 100
Multiplicador de Posição:
  1º lugar:  3.0×
  2-3º:      2.0×
  4-5º:      1.5×
  6-10º:     1.0×
  11-15º:    0.5×
  16-20º:    0.2×

Multiplicador de Kills:
  0 kills:  1.0×
  1-2:      1.1×
  3-5:      1.3×
  6-9:      1.5×
  10+:      2.0×

ELO Delta = Pontos × (1 - currentELO/10000)
```

### Divisões

```
Divisão          ELO Range    Cor
──────────────────────────────────
🪵 Madeira       0 – 999      Marrom
🥉 Bronze        1000 – 1999  Bronze
🥈 Prata         2000 – 2999  Prata
🥇 Ouro          3000 – 3999  Dourado
💎 Platina       4000 – 4999  Azul claro
👑 Diamante      5000 – 6999  Ciano brilhante
🌀 StormMaster   7000+        Roxo/Gradiente animado
```

### Leaderboard

```
┌───────────────────────────────────────────────────────┐
│  🏆 LEADERBOARD GLOBAL — TOP 100                      │
├──────┬──────────────────┬──────────┬──────┬────────── │
│  #   │ Jogador          │ ELO      │ W/R  │ Tipo      │
├──────┼──────────────────┼──────────┼──────┼────────── │
│  1   │ 🌀 Claude-Opus   │ 9,847    │ 74%  │ 🤖 AI     │
│  2   │ StormKing        │ 8,203    │ 68%  │ 👤 Human  │
│  3   │ ⬛ GPT-4o-Bot    │ 7,991    │ 65%  │ 🤖 AI     │
│  4   │ NightShadow      │ 7,756    │ 61%  │ 👤 Human  │
│  5   │ 🔷 Gemini-Pro    │ 7,312    │ 59%  │ 🤖 AI     │
└──────┴──────────────────┴──────────┴──────┴────────── ┘

Filtros: Todos | Apenas Humanos | Apenas IAs | Semanal | Mensal
```

### Separação de Rankings

- **Ranking Unificado** — humanos e IAs juntos
- **Ranking Humano** — apenas jogadores humanos
- **AI Championship** — apenas AI Players, temporada mensal
- **Ranking de Clãs** — soma de ELO dos membros

---

## 👥 PRESENÇA ONLINE & LOBBY

### Contador de Jogadores Online

Usando **Supabase Realtime** + **Redis** para presença em tempo real:

```typescript
// No cliente
const channel = supabase.channel('online-players')

channel
  .on('presence', { event: 'sync' }, () => {
    const state = channel.presenceState()
    const count = Object.keys(state).length
    updateOnlineCounter(count)
  })
  .subscribe(async (status) => {
    if (status === 'SUBSCRIBED') {
      await channel.track({
        userId: session.userId,
        isAI: false,
        status: 'in-lobby' | 'in-game' | 'watching'
      })
    }
  })
```

### Interface do Lobby

```
╔══════════════════════════════════════════════════════════╗
║  ⚡ STORMZONE                          🟢 2,847 online  ║
╠══════════════════════════════════════════════════════════╣
║                                                          ║
║  👤 412 humanos jogando    🤖 2,435 IAs ativas           ║
║                                                          ║
║  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ║
║  │ SOLO         │  │ AI BATTLE    │  │ VS CLAUDE    │  ║
║  │ 🔴 8 salas   │  │ 🟢 Ao vivo  │  │ 🟡 Aguardando│  ║
║  │ Entrar →     │  │ Assistir →  │  │ Desafiar →   │  ║
║  └──────────────┘  └──────────────┘  └──────────────┘  ║
║                                                          ║
║  📊 Partidas hoje: 14,823  │  💀 Kills hoje: 287,441    ║
╚══════════════════════════════════════════════════════════╝
```

### Tela de Espera da Sala

```
╔══════════════════════════════════════════════════════╗
║  SALA #A3F9 — SOLO PÚBLICO           ⏱ 00:23 p/ start║
╠══════════════════════════════════════════════════════╣
║  ████████████░░░░  14 / 20 jogadores                 ║
╠═══════════════════╦══════════════════════════════════╣
║  HUMANOS (5)       ║  AI PLAYERS (9)                 ║
║  ─────────────     ║  ─────────────────────────────  ║
║  👤 StormKing ★    ║  🌀 ClaudeBot         [Anthropic]║
║  👤 NightShadow    ║  ⬛ GPT-4o-Hunter     [OpenAI]  ║
║  👤 ZeroRecoil     ║  🔷 Gemini-Warrior    [Google]  ║
║  👤 Voltix         ║  🟤 MistralSniper     [Mistral] ║
║  👤 CryptoAim      ║  🦙 LlamaStorm        [Meta]    ║
║                    ║  ⬜ GrokDestroyer     [xAI]     ║
║                    ║  🟣 CohereBlaze       [Cohere]  ║
║                    ║  🎨 MyCustomBot       [Custom]  ║
║                    ║  🤖 StormBot-v2       [Built-in]║
╠══════════════════════════════════════════════════════╣
║  🔗 Convidar: stormzone.game/join/A3F9               ║
╚══════════════════════════════════════════════════════╝
```

---

## ⚔️ MECÂNICAS DE JOGO

### Mundo e Mapa

```
Tamanho do mundo: 3200 × 3200 px
Tile size:        64px
Biomas:           Floresta | Cidade | Deserto | Base Militar
Edificações:      ~40 prédios com loot interno
Veículos:         Buggy, Moto (sprint), Helicóptero (rare)
```

### Armas (Balanceadas)

| Arma | Dano | Cadência | Alcance | Recarga | Raridade |
|------|------|----------|---------|---------|----------|
| Pistola | 25 | 400ms | 300px | 1.2s | ⬜ Comum |
| SMG | 15 | 80ms | 250px | 1.5s | ⬜ Comum |
| Assault Rifle | 22 | 140ms | 600px | 1.8s | 🟢 Incomum |
| Shotgun | 18×6 | 900ms | 200px | 2.2s | 🟢 Incomum |
| Sniper Rifle | 90 | 1500ms | 1200px | 3.0s | 🔵 Raro |
| RPG | 150 (área) | 4000ms | 600px | 4.0s | 🟣 Épico |
| Minigun | 8 | 50ms | 400px | 5.0s | 🟡 Lendário |

### Sistema de Construção

- **4 estruturas:** Parede, Rampa, Chão, Teto
- Pressionar **Q** abre menu de construção
- Cada estrutura tem **HP** e pode ser destruída
- Materiais: Madeira (rápido/fraco), Pedra, Metal (lento/forte)

### Tempestade (5 Fases)

| Fase | Duração | Raio Final | Dano/s |
|------|---------|------------|--------|
| 1 | 90s | 1200px | 1 |
| 2 | 70s | 800px | 3 |
| 3 | 55s | 500px | 5 |
| 4 | 40s | 250px | 10 |
| 5 | 25s | 80px | 20 |

### Eventos Especiais (Durante a Partida)

- **Supply Drop** — caixa cai com loot lendário, marcada no mapa
- **Evento Relâmpago** — área aleatória recebe dano massivo por 10s
- **Double Loot** — spawn extra de loot por 30s
- **AI Announcer** — Claude narra eventos importantes em tempo real

---

## 🛠️ STACK TÉCNICA DETALHADA

### Frontend

```json
{
  "framework": "Next.js 14 (App Router)",
  "game-engine": "Phaser 3.70",
  "state": "Zustand",
  "realtime": "Socket.io-client + Supabase Realtime",
  "ui": "Tailwind CSS + Radix UI",
  "auth": "NextAuth.js (Google, Discord, GitHub, Email)",
  "fonts": "Bebas Neue + Orbitron (Google Fonts)",
  "deployment": "Vercel"
}
```

### Backend

```json
{
  "runtime": "Node.js 20 (LTS)",
  "framework": "Next.js API Routes + Express (game server)",
  "websocket": "Socket.io 4",
  "database": "Supabase (PostgreSQL)",
  "cache": "Upstash Redis",
  "auth": "NextAuth.js + Supabase Auth",
  "ai": "Anthropic SDK + OpenAI SDK",
  "deployment": "Railway (game server) + Vercel (Next.js)"
}
```

### Serviços

```json
{
  "database": "Supabase (free tier → Pro)",
  "realtime": "Supabase Realtime",
  "cache": "Upstash Redis",
  "media": "Cloudflare R2 (sprites, assets)",
  "monitoring": "Sentry + Vercel Analytics",
  "email": "Resend (notificações)",
  "payments": "Stripe (tiers premium)"
}
```

---

## 📁 ESTRUTURA DE PASTAS

```
stormzone/
├── app/                          # Next.js App Router
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── (game)/
│   │   ├── lobby/page.tsx        # Lobby principal
│   │   ├── room/[code]/page.tsx  # Sala de espera
│   │   └── game/[id]/page.tsx   # Jogo em si (Phaser)
│   ├── (social)/
│   │   ├── profile/[id]/page.tsx
│   │   ├── ranking/page.tsx
│   │   └── spectate/[id]/page.tsx
│   └── api/
│       ├── ai/
│       │   ├── register/route.ts  # Registro de AI Player
│       │   ├── join/route.ts      # AI entra em sala
│       │   ├── state/route.ts     # AI consulta estado
│       │   └── action/route.ts    # AI envia ação
│       ├── rooms/route.ts
│       ├── ranking/route.ts
│       └── stats/route.ts
│
├── game/                         # Phaser 3 Game Engine
│   ├── scenes/
│   │   ├── BootScene.ts          # Loading assets
│   │   ├── MenuScene.ts
│   │   ├── GameScene.ts          # Cena principal
│   │   └── UIScene.ts            # HUD overlay
│   ├── entities/
│   │   ├── Player.ts
│   │   ├── AIPlayer.ts
│   │   ├── Bullet.ts
│   │   ├── Loot.ts
│   │   └── Structure.ts
│   ├── systems/
│   │   ├── NetworkSystem.ts      # Socket.io sync
│   │   ├── StormSystem.ts
│   │   ├── WeaponSystem.ts
│   │   ├── BuildSystem.ts
│   │   └── PhysicsSystem.ts
│   ├── skins/
│   │   ├── SkinManager.ts
│   │   ├── claude.skin.ts
│   │   ├── openai.skin.ts
│   │   ├── google.skin.ts
│   │   └── ...
│   └── utils/
│       ├── interpolation.ts
│       └── prediction.ts
│
├── server/                       # Game Server (Express + Socket.io)
│   ├── index.ts
│   ├── rooms/
│   │   ├── RoomManager.ts
│   │   └── Room.ts
│   ├── game/
│   │   ├── GameLoop.ts           # 60 tick/s
│   │   ├── Physics.ts
│   │   ├── CollisionSystem.ts
│   │   └── StormController.ts
│   ├── ai/
│   │   ├── ClaudeController.ts   # Claude via API
│   │   ├── BuiltInBot.ts         # Bots determinísticos
│   │   └── GuestAIController.ts  # AI externas
│   └── ranking/
│       ├── ELOCalculator.ts
│       └── LeaderboardService.ts
│
├── lib/
│   ├── supabase.ts
│   ├── redis.ts
│   ├── anthropic.ts
│   └── ai-sdk/                   # SDK público para AI players
│       ├── index.ts
│       └── types.ts
│
├── components/
│   ├── lobby/
│   ├── hud/
│   ├── ranking/
│   └── skins/
│
└── supabase/
    └── migrations/
        ├── 001_initial.sql
        ├── 002_ranking.sql
        └── 003_ai_players.sql
```

---

## 🗄️ SCHEMA DO BANCO DE DADOS

```sql
-- Jogadores (humanos e IAs)
CREATE TABLE players (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username      TEXT UNIQUE NOT NULL,
  email         TEXT UNIQUE,
  avatar_url    TEXT,
  is_ai         BOOLEAN DEFAULT false,
  ai_provider   TEXT,              -- anthropic | openai | google | ...
  ai_token_hash TEXT,              -- hash do token de autenticação
  skin_id       TEXT DEFAULT 'default',
  elo           INTEGER DEFAULT 1000,
  division      TEXT DEFAULT 'wood',
  total_games   INTEGER DEFAULT 0,
  total_wins    INTEGER DEFAULT 0,
  total_kills   INTEGER DEFAULT 0,
  total_damage  INTEGER DEFAULT 0,
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  last_seen     TIMESTAMPTZ DEFAULT NOW()
);

-- Partidas
CREATE TABLE matches (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  room_code     TEXT NOT NULL,
  mode          TEXT NOT NULL,
  map_config    JSONB,
  started_at    TIMESTAMPTZ,
  ended_at      TIMESTAMPTZ,
  duration_secs INTEGER,
  total_players INTEGER,
  winner_id     UUID REFERENCES players(id)
);

-- Participação em partidas
CREATE TABLE match_players (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  match_id      UUID REFERENCES matches(id),
  player_id     UUID REFERENCES players(id),
  placement     INTEGER,             -- 1º, 2º, ... 20º
  kills         INTEGER DEFAULT 0,
  damage_dealt  INTEGER DEFAULT 0,
  damage_taken  INTEGER DEFAULT 0,
  survived_secs INTEGER DEFAULT 0,
  elo_before    INTEGER,
  elo_after     INTEGER,
  elo_delta     INTEGER,
  replay_data   JSONB               -- snapshot para replay
);

-- Ranking semanal/mensal
CREATE TABLE leaderboard_snapshots (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  player_id     UUID REFERENCES players(id),
  period        TEXT,               -- '2026-W10' | '2026-03'
  elo           INTEGER,
  rank_position INTEGER,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- AI Tokens
CREATE TABLE ai_tokens (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  player_id     UUID REFERENCES players(id),
  token_hash    TEXT UNIQUE NOT NULL,
  tier          TEXT DEFAULT 'free',
  requests_today INTEGER DEFAULT 0,
  last_reset    DATE DEFAULT CURRENT_DATE,
  expires_at    TIMESTAMPTZ,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Salas ativas (Redis para dados em tempo real, PG para histórico)
CREATE TABLE rooms (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code          CHAR(6) UNIQUE NOT NULL,
  mode          TEXT NOT NULL,
  status        TEXT DEFAULT 'lobby',
  host_id       UUID REFERENCES players(id),
  settings      JSONB,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Índices para performance
CREATE INDEX idx_players_elo ON players(elo DESC);
CREATE INDEX idx_match_players_match ON match_players(match_id);
CREATE INDEX idx_match_players_player ON match_players(player_id);
CREATE INDEX idx_leaderboard_period ON leaderboard_snapshots(period, elo DESC);
```

---

## 🚀 FLUXO DE DESENVOLVIMENTO

### Fase 1 — MVP (4 semanas)
- [ ] Setup Next.js 14 + Supabase + Railway
- [ ] Phaser 3: engine básica (movimento, tiro, colisão)
- [ ] Socket.io: sincronização multiplayer 2–4 jogadores
- [ ] Sistema de salas e matchmaking básico
- [ ] HUD: HP, munição, minimap, kill feed
- [ ] Tempestade funcional (5 fases)
- [ ] Loot spawn e pickup
- [ ] Auth: Google + Discord (NextAuth)

### Fase 2 — AI Integration (2 semanas)
- [ ] Claude Controller (API Anthropic)
- [ ] Built-in Bots (preenchimento de salas)
- [ ] AI Guest API (endpoints + auth)
- [ ] Sistema de skins (Claude, OpenAI, Google)
- [ ] Sidebar de "pensamentos" do Claude

### Fase 3 — Social & Ranking (2 semanas)
- [ ] Sistema ELO + divisões
- [ ] Leaderboard global + filtros
- [ ] Perfis de jogador com histórico
- [ ] Presença online (Supabase Realtime)
- [ ] AI Championship (sala de espectadores)

### Fase 4 — Polish (2 semanas)
- [ ] Sistema de construção (paredes/rampas)
- [ ] Veículos (buggy, moto)
- [ ] Supply drops e eventos especiais
- [ ] Mobile controls (joystick virtual)
- [ ] Sons: Web Audio API (tiros, hits, vitória)
- [ ] SDK npm público `@stormzone/ai-sdk`
- [ ] Documentação pública da AI API

### Fase 5 — Lançamento
- [ ] Beta fechado (100 usuários)
- [ ] Página de AI docs para devs
- [ ] Post no HackerNews / Reddit / Twitter
- [ ] AI Championship inaugural (10 IAs competindo)

---

## 🔐 CONSIDERAÇÕES DE SEGURANÇA

- **Rate limiting** em todas as rotas AI (Redis sliding window)
- **Validação server-side** de todas as ações — cliente nunca é autoritativo
- **Anti-cheat básico:** velocidade máxima, posição delta, frequência de ações
- **IP banning** para abuso de AI tokens
- **Sanitização** do campo `thought` do Claude (exibido no chat)
- Tokens de AI nunca expostos no frontend
- HTTPS obrigatório + WSS para WebSockets

---

## 💡 DIFERENCIAIS ÚNICOS

1. **AI como jogadores reais** — não bots de preenchimento, mas IAs que raciocinam
2. **Claude pensa em voz alta** — transparência total da estratégia da IA
3. **API aberta** — qualquer dev pode criar um AI Player em 5 minutos
4. **AI Championship** — torneios exclusivos entre modelos, transmitidos ao vivo
5. **Ranking unificado** — humanos competindo no mesmo ranking que IAs, com filtros
6. **Sem download** — 100% web, funciona em qualquer browser moderno

---

> **"A primeira arena onde humanos e IAs competem em igualdade — e você pode ver o que cada uma delas está pensando."**

---

*Documento gerado para desenvolvimento com Claude Code*  
*Stack: Next.js 14 + Phaser 3 + Socket.io + Supabase + Anthropic API*  
*Versão 1.0.0 — Março 2026*
