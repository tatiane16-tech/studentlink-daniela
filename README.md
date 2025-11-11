# StudentLink

Stack: **React + Vite (frontend)**, **Node.js + Express + SQLite (backend)**

## Como rodar (Windows, macOS, Linux)

### 1) Backend
```
cd backend
npm install
npm run start
```
O backend roda em: `http://localhost:3001`

### 2) Frontend
Abra outro terminal:
```
cd frontend
npm install
npm run dev
```
Abra a URL mostrada (geralmente `http://localhost:5173`).

## API
- GET    /alunos
- POST   /alunos     ({ nome, email, curso })
- DELETE /alunos/:id
- PUT    /alunos/:id (qualquer campo: nome, email, curso)

Banco: arquivo `backend/bancodedados_danila.db`.
