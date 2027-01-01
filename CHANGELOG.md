# Changelog

## Não lançado

## 1.3.0 — 2027-01-01

### Mudanças de negócio

- Lançar versão passa a ter aprovação: um pedido de integração leva a `develop` para a release antes de a versão existir, e a versão publicada sai sempre da `main`.

### Mudanças técnicas

- Regras, playbooks, skills e personas dos agentes saíram da pasta do Cursor e passaram para as do Claude Code e do Pi; a configuração do Cursor e do Codex foi removida.
- GitHub Actions passa a cuidar do pull request automático, da versão e da verificação de segredos; as demais checagens ficam nos hooks locais.
- Automação de versão no GitHub Actions passa ao fluxo com aprovação, com fechamento automático do changelog e branches `ajuste/` e `retorno/`.

## 1.2.1 — 2026-12-24

### Mudanças de experiência

- Na tela de provedores, o nome de cada tarefa ganha espaço em relação aos campos.

## 1.2.0 — 2026-12-24

### Mudanças de negócio

- Escolha do provedor e do modelo de IA por tarefa, com custo estimado por sessão e orçamento mensal.
- Resumo opcional da sessão, desativado por padrão.

### Mudanças de experiência

- Novo painel "Provedores de IA e custos", com teste de conexão e tarifas.

### Mudanças técnicas

- Configuração e uso persistidos; alterações exigem permissão de administração e modelos sem tarifa são recusados quando o teto bloqueia.
- Design system INTEIRO atualizado para a versão 2.0.1.
- Testes e build no Jenkins; ajustes na geração automática de versão e guia de configuração dos provedores.

## 1.1.0 — 2026-11-27

Primeira versão publicada, reunindo o trabalho desde agosto.

### Mudanças de negócio

- Revisão de aplicações web com navegação real, comentários por voz e linha do tempo exportável para uso com modelos de linguagem.
- Extensão de navegador para gravar as sessões.
- O provedor de transcrição passa a ser obrigatório e escolhido explicitamente (OpenAI ou OpenRouter), sem troca automática; cota esgotada encerra a transcrição.

### Mudanças de experiência

- A fala é dividida nos momentos dos cliques, sem cortar palavras, e associada ao estado da tela.
- Página de detalhe de cada sessão.
- Interface e extensão com o design system INTEIRO e a fonte Recursive.

### Mudanças técnicas

- Sessões espelhadas em banco de dados e armazenamento de objetos, com imagem de contêiner.
- Dependências do design system versionadas no repositório.
- Fluxo de branches, verificações, configuração do harness e versão automática.
