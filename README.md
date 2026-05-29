# InstaFiltrar

Aplicacao local para monitorar follows e unfollows de perfis publicos do Instagram, com snapshots em SQLite.

## Stack

- Next.js App Router
- TypeScript
- Tailwind CSS
- Playwright ou HikerAPI
- Zod
- Prisma/SQLite

## Rodar

```bash
npm install
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000), digite um `@username` e clique em **Monitorar**.

## Recursos

- Monitora ate 5 perfis publicos simultaneamente.
- Cria baseline no primeiro scan e compara os proximos snapshots.
- Mostra timeline de follows e unfollows com horario.
- Mostra estatisticas do mes, historico de snapshots, breakdown por genero e privacidade.
- Permite filtros na timeline e na lista atual de seguindo.
- Pode fazer auto refresh horario enquanto a tela estiver aberta.
- Pode emitir notificacoes locais do navegador quando novas mudancas aparecem.

## Limitacao importante

O primeiro scan cria apenas o baseline. Follows e unfollows reais so aparecem depois de uma nova analise comparavel do mesmo perfil. Perfis privados ou indisponiveis nao podem ser monitorados com confiabilidade.

## Scripts

- `npm run dev`: inicia o Next.js
- `npm run build`: build de producao
- `npm run start`: serve o build
- `npm run lint`: roda ESLint
- `npm run scan -- username`: roda a consulta pelo terminal
