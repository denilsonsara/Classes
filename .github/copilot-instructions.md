# Instruções rápidas para agentes AI (GitHub Copilot / similares)

Resumo curto
- Projeto: site estático simples com `classes.html` e `script.js`.
- Objetivo principal para um agente: atuar sobre pequenos ajustes de front-end (HTML/JS/CSS), corrigir bugs locais e melhorar interatividade.

Arquitetura e "big picture"
- Estrutura mínima: arquivos na raiz:
  - `classes.html` — marcação HTML principal.
  - `script.js` — código JavaScript que manipula o DOM.
- Não existe sistema de build, dependências NPM, ou backend neste repositório.
- Fluxo de dados: eventos do usuário (cliques/forms) -> manipulação no `script.js` -> atualização do DOM.

Padrões e convenções do projeto
- Arquivos em letra minúscula na raiz (`classes.html`, `script.js`).
- JavaScript usado de forma imperativa e direta no DOM (sem frameworks). Exemplo esperado:
  - Seleção: `const button = document.querySelector('#meuBtn')`
  - Listener: `button.addEventListener('click', () => { ... })`
- Evitar transformações de arquitetura grandes (introduzir bundlers, frameworks ou gerar package.json) salvo autorização explícita do mantenedor.

O que é imediatamente necessário / observações encontradas
- `script.js` atualmente está incompleto: contém apenas `const buttom`. Provável correção típica:
  - Renomear para `const button` e inicializar com `document.querySelector(...)` ou concluir a declaração.
- Ao editar, mantenha mudanças pequenas e explícitas — este é um site de demonstração/ensino, portanto prefira claridade ao invés de soluções complexas.

Como testar localmente / fluxo de desenvolvimento
- Não há comando de build. Para testar:
  1. Abra `classes.html` diretamente no navegador.
  2. Ou use um servidor estático simples (se disponível):
     - Python: `python -m http.server 8000` (a partir da pasta do projeto) e abra http://localhost:8000/classes.html
     - VS Code: usar extensão Live Server e abrir `classes.html`.
- Depuração: usar Console/DevTools do navegador para inspeção de erros JS e breakpoints.

Como um agente deve propor mudanças
- Faça mudanças menores, por arquivo. Exemplos aceitáveis:
  - Completar declarações em `script.js` (ex.: inicializar elementos do DOM, adicionar listeners).
  - Corrigir nomes de variáveis (ex.: `buttom` -> `button`).
- Não introduza ferramentas externas (como bundlers, linters ou frameworks) sem instruções explícitas do mantenedor.

Referências de arquivos chave
- `classes.html` — ponto de entrada da UI. Procure IDs/classes usadas pelo `script.js`.
- `script.js` — lugar onde manipulações DOM e lógica interativa devem ser implementadas.

Perguntas para clarificar (quando propor PRs)
- Deseja que eu corrija a declaração incompleta em `script.js` ou devo abrir uma sugestão menor (comentário) no código?
- Posso adicionar um pequeno servidor de desenvolvimento (npm/python) para facilitar testes locais?

Fim — peça de feedback
- Revise este arquivo e diga se quer que eu:
  - A) Corrija automaticamente `script.js` (com uma mudança mínima).
  - B) Apenas proponha as mudanças como comentário / PR template.
