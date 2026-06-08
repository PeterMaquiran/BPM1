# BPM1



# 🧠 BPM Designer — Architecture (Visual Guide)

---

## 🔷 Core Flow

```
👤 User
   ↓
🖥 UI
   ↓
⚡ Live Query
   ↓
💾 Local DB  ← (single source of truth)
   ↓
🌐 Sync Layer
   ↓
☁️ Backend / Other Users
   ↓
🌐 Sync Layer
   ↓
💾 Local DB
   ↓
⚡ Live Query
   ↓
🖥 UI updates
```

---

## 🧱 The System (3 Pieces)

```
        ┌───────────────┐
        │     🖥 UI      │
        │ (React Flow)  │
        └──────┬────────┘
               │ reads
               ▼
        ┌───────────────┐
        │ ⚡ Live Query  │
        └──────┬────────┘
               │ watches
               ▼
        ┌───────────────┐
        │ 💾 Local DB    │
        │ (THE STATE)   │
        └──────┬────────┘
               │ syncs
               ▼
        ┌───────────────┐
        │ 🌐 Sync Layer  │
        └──────┬────────┘
               │
               ▼
        ☁️ Backend / Others
```

---

## 🔁 What Happens

### ✍️ Local Change

```
User action
   ↓
UI writes → 💾 DB
   ↓
⚡ Live Query reacts
   ↓
UI updates
   ↓
🌐 Sync sends
```

---

### 🌍 Remote Change

```
🌐 Sync receives
   ↓
Writes → 💾 DB
   ↓
⚡ Live Query reacts
   ↓
UI updates
```

---

## 🏁 One Line

```
UI reads from DB (via Live Query).
Everything writes to DB.
DB drives everything.
```

---

## 🔥 Pattern

```
Local-first → Sync later
```

---
