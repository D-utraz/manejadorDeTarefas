# Tarefas de bolso

Gerenciador de tarefas diário, instalável como app (PWA), que funciona offline e sincroniza entre celular e notebook. Cada tarefa tem etapas, notas, prioridade, tags e repetição, e o progresso aparece num gráfico de evolução por tag.

**Demo:** https://d-utraz.github.io/tarefas/

> A demo exige login com Google e o banco é restrito à conta do autor (regras do Firestore por UID). Você consegue abrir o app, mas não vai ver nem gravar dados. Para testar com a sua conta, faça um fork e configure o seu próprio projeto Firebase (veja [Rodando com o seu Firebase](#rodando-com-o-seu-firebase)).

<!-- Adicione uma captura de tela ou GIF em docs/ e descomente a linha abaixo -->
<!-- ![Tarefas de bolso](docs/screenshot.png) -->

## Funcionalidades

- **Tarefas por dia**, com navegação entre dias, anel de progresso e etapas marcáveis.
- **Notas**, **prioridade** (alta, normal, baixa, com ordenação automática) e **tags** por tarefa.
- **Recorrência**: diária, dias úteis, semanal ou dias escolhidos. As ocorrências têm ID determinístico, o que evita duplicatas entre aparelhos.
- **Exclusão em série**: apagar uma ocorrência recorrente remove o modelo e as ocorrências daquela data em diante, preservando as anteriores.
- **Busca** por nome, etapa ou nota.
- **Gráfico de evolução** em linhas: uma linha por tag selecionada, com métricas de etapas concluídas, tarefas concluídas ou % de conclusão, em 7, 30 ou 90 dias.
- **Atalhos de teclado**: `N` nova tarefa, `/` busca, `←` e `→` trocam o dia.
- **Offline-first**: edite sem conexão e as mudanças sincronizam quando a rede volta, com indicador de estado (sincronizado, salvando, offline, erro).
- **Logout seguro**: espera as gravações pendentes e apaga o cache local do aparelho.
- Tema claro e escuro automático.

## Stack

| Camada | Tecnologia |
|---|---|
| Interface | HTML, CSS e JavaScript puros em um único arquivo (ES modules, sem build) |
| Gráficos | SVG gerado em JavaScript, sem biblioteca |
| Login | Firebase Authentication (Google) |
| Dados | Cloud Firestore com `persistentLocalCache` |
| Offline e instalação | PWA: `manifest.json` e service worker (stale-while-revalidate) |
| Hospedagem | GitHub Pages |

## Arquitetura

```mermaid
flowchart LR
  U[Celular / Notebook] -->|HTTPS| P[GitHub Pages<br/>arquivos estáticos]
  U --> SW[Service worker<br/>cache do app]
  U -->|login| A[Firebase Auth]
  U <-->|tempo real + cache offline| F[(Firestore<br/>users/uid/tasks<br/>users/uid/templates)]
```

- **Estado e render:** o estado vive em um objeto único; cada evento altera o estado, chama `save()` e redesenha a tela.
- **Sincronização por diff:** `save()` compara cada tarefa com o último estado sincronizado e grava só as que mudaram (um documento por tarefa), o que reduz conflitos entre aparelhos.
- **Listeners:** `onSnapshot` mantém os aparelhos em sincronia e só redesenha quando os dados mudam, para não perder o que está sendo digitado.
- **Recorrência:** as ocorrências do dia são criadas só com dados confirmados pelo servidor, para não sobrescrever o progresso feito em outro aparelho.

## Estrutura do projeto

```
index.html      app completo (HTML, CSS e JS)
manifest.json   metadados do PWA
sw.js           service worker (cache do app, SDK e fontes)
icon-192.png    ícones do PWA
icon-512.png
firestore.rules regras de segurança do Firestore
```

## Rodando com o seu Firebase

1. Faça um fork ou clone do repositório.
2. No [console do Firebase](https://console.firebase.google.com), crie um projeto no plano gratuito (Spark).
3. Em **Authentication**, ative o provedor **Google** e, em **Configurações → Domínios autorizados**, adicione o domínio onde vai publicar (`localhost` já vem liberado).
4. Em **Firestore Database**, crie o banco em **modo de produção**.
5. Em **Configurações do projeto**, registre um app Web e copie o objeto `firebaseConfig`. Cole-o no `index.html`, no lugar do existente.
6. Em **Firestore → Regras**, publique o conteúdo de `firestore.rules`. Troque o UID pelo seu para restringir o acesso à sua conta (Authentication → Usuários).
7. Teste localmente:
   ```bash
   npx serve .
   ```
8. Publique: em **Settings → Pages** do GitHub, use a branch `main` na raiz.

Ao publicar uma versão nova, incremente o `CACHE` no `sw.js` (`tarefas-v5`, `tarefas-v6`...) para os aparelhos descartarem o cache antigo.

## Segurança

- O `firebaseConfig` é público por natureza; a proteção dos dados vem das **regras do Firestore**, que só permitem acesso ao documento do próprio usuário (e, neste projeto, apenas ao UID do autor).
- Todo texto digitado é escapado antes de entrar no HTML.
- Não guarde informações sensíveis (senhas, documentos, cartões) no app.

## Próximos passos

- Campo numérico por etapa (carga, minutos, páginas) e métrica de soma no gráfico.
- Exportar e importar JSON.
- Heatmap anual e streak de dias concluídos.

## Autor

**Lorenzo Dutra Muller**, [@D-utraz](https://github.com/D-utraz)
