# Estado de verificação — MiraFriends SITE

## Correções e recursos implementados

- URLs do backend atualizadas para `https://server-1-ef73.onrender.com`; o guia do Render também usa o mesmo endereço.
- Avatares normalizados com URL absoluta do servidor e exibidos em feed, busca, amizades, stories, vídeos e perfis públicos.
- Tela de perfil público carrega o cabeçalho separadamente das publicações; falha ao obter posts não bloqueia a visualização da foto, do banner e dos dados do perfil.
- Mirax e Kwamis conversam pelo mecanismo local do servidor. Mirax pode ler suas respostas em voz alta pela voz em português do navegador; Kwamis respondem somente por mensagens.
- O chat mantém histórico e apresenta links/trechos das Wikis quando a pergunta exige pesquisa online. Perguntas conversacionais simples não são enviadas à pesquisa.
- Permanecem as funcionalidades anteriores do frontend, incluindo identidade visual dos 19 Miraculous e área Ao vivo.

## Verificações executadas

- Análise sintática JSX de `site-app.jsx` com TypeScript: aprovada.
- Backend: `npm run check` aprovado; `npm test` com 38 testes aprovados, 0 falhas e 1 ignorado.
- Testes cobrem rotas de perfil/avatar, URLs de mídia, conversas de Mirax/Kwamis, identificação de perguntas factuais e retorno de fontes Wiki.

## Ainda não verificado em ambiente real

- O build Vite completo não foi concluído: as dependências do frontend não estavam instaladas e `npm install` excedeu o tempo disponível por dificuldade de acesso ao registro npm.
- Não houve teste visual no Android nem consulta ao Render/Neon de produção. A confirmação final das fotos de outros usuários depende de publicar frontend e backend compatíveis e configurar `CORS_ORIGINS` com a origem exata do site.
- A voz do Mirax depende de `SpeechSynthesis` e de voz em português disponibilizada pelo navegador/app. Os Kwamis não usam saída de áudio.
