# Diretrizes de Desenvolvimento: Landing Page

## 1. Objetivo
Projeto focado na construção de uma landing page leve, responsiva e moderna, servindo como teste de integração entre GitHub Copilot CLI, VS Code e Docker.

## 2. Stack Tecnológica
- HTML5 semântico.
- CSS3 puro (sem frameworks pesados nesta etapa inicial, focando em Flexbox/Grid).
- JavaScript Vanilla (apenas se houver necessidade de interatividade simples).
- Infraestrutura: O ambiente de desenvolvimento e testes locais deve ser containerizado, mantendo o sistema operacional hospedeiro limpo.

## 3. Padrões de Código e Arquitetura
- Separação clara de responsabilidades: arquivos independentes para .html, .css e .js.
- Estrutura de pastas limpa: ativos visuais (imagens, ícones) devem ficar em /assets.
- O código deve ser modular. Evite arquivos gigantes; se o CSS passar de 300 linhas, avalie a separação por componentes.

## 4. Tom de Voz e Textos (Copywriting e Comentários)
- Todo o texto gerado para a página (títulos, descrições, botões) deve ser direto, humano e objetivo.
- É terminantemente proibido o uso de jargões exagerados, termos de marketing clichês ou frases que soem artificialmente entusiasmadas ("AI-looking"). A linguagem deve transparecer autoria humana genuína.
- Comentários no código devem explicar o porquê de uma decisão arquitetônica, e não o que o código faz.

## 5. Fluxo com IA
- Comandos sugeridos para o terminal devem ser compatíveis com PowerShell ou prompt de comando do Windows.
- Antes de sugerir implementações complexas, a IA deve propor a estrutura básica em blocos pequenos.
