# A Última Centelha — PWA (React + Vite)

RPG online inspirado em Dark Souls, com:
- Fichas (atributos: Fé, Inteligência, Vitalidade, Força, Vigor, Conjuração)
- Inventário e equipamentos (armas com dano ex: `1d8+2`)
- D20 clicável (ícone) para rolagem pública com histórico
- Sala de campanha com chat e log
- Painel do Mestre: iniciar/encerrar combate, ordem de iniciativa automática
- PWA instalável (manifest + service worker via `vite-plugin-pwa`)
- Multiplayer básico com Firebase Realtime Database (fallback local se não configurar)

## Como rodar
```bash
npm install
npm run dev
```

## Build e deploy (GitHub Pages)
- Gere a build: `npm run build`
- Publique a pasta `dist/` no GitHub Pages (ou use Vercel/Netlify).

## Firebase (opcional para multiplayer online)
Crie um projeto no Firebase e ative o **Realtime Database** (modo teste).  
Crie um arquivo `.env` na raiz com:
```
VITE_FB_API_KEY=...
VITE_FB_AUTH_DOMAIN=...
VITE_FB_DB_URL=https://SEU-PROJ.firebaseio.com
VITE_FB_PROJECT_ID=...
VITE_FB_BUCKET=...
VITE_FB_SENDER=...
VITE_FB_APPID=...
```
Sem isso, o app funciona em modo local (dados por `localStorage`) para testes.

## Instalar como App (PWA)
Abra o site publicado e use "Adicionar à tela inicial" / "Install App".
