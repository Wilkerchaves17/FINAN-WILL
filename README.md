# Controle Financeiro — App pessoal (PWA)

App de controle financeiro pessoal com sincronização via Firebase (Auth + Firestore).

## Arquivos
- `index.html` — o app completo (HTML/CSS/JS)
- `manifest.json` — manifesto PWA (instalação no celular)
- `sw.js` — service worker (cache do app)
- `icon-192.png` / `icon-512.png` — ícones

## Como publicar (GitHub Pages)
1. Crie um repositório novo (ex.: `financeiro`) na sua conta GitHub
2. Envie os 5 arquivos para a raiz do repositório
3. Settings → Pages → Branch: `main` / pasta `/ (root)` → Save
4. O app ficará em `https://SEU-USUARIO.github.io/financeiro/`

## Configurações obrigatórias no Firebase
1. **Domínio autorizado**: Authentication → Settings → Authorized domains →
   adicionar `SEU-USUARIO.github.io`
2. **Regras do Firestore**: Firestore → Regras → colar o conteúdo de `firestore.rules`
   (arquivo neste pacote) → Publicar

## Como instalar no celular
- **Android (Chrome)**: abra o link → menu ⋮ → "Adicionar à tela inicial" / "Instalar app"
- **iPhone (Safari)**: abra o link → botão compartilhar → "Adicionar à Tela de Início"

## Uso
- **Início**: saldo do mês, acumulado, gráfico de 6 meses, maiores gastos
- **Lançamentos**: lista por dia, filtros, botão ↺ Recorrentes copia os lançamentos
  marcados como recorrentes do mês anterior para o mês atual
- **Categorias**: criar/editar/excluir (o botão + nessa aba cria categoria)
- Navegue entre meses pelas setas ‹ ›
