# DNZ Games.AI V2.4 — Changelog

## Resumo da Atualização
A versão **V2.4** consolida toda a plataforma **DNZ Games.AI** como um produto profissional pronto para uso no celular e no computador, corrigindo falhas de integração da V2.3, ocultando detalhes internos de infraestrutura na interface pública, aprimorando o Estúdio integrado e fortalecendo a segurança do backend.

---

## Principais Melhorias por Arquivo

### 1. `worker.js` (Segurança, CORS, Mensagens Amigáveis e Multi-API)
- **CORS Atualizado:** Preservado o domínio anterior (`https://purezanacara-beep.github.io`) e adicionado o novo domínio oficial (`https://cttlucas84-ops.github.io`), mantendo suporte dinâmico à variável `ALLOWED_ORIGINS`.
- **Ocultação de Detalhes Internos:** Removidos nomes de provedores, nomes de modelos internos, contagens de chaves e mensagens de erro técnicas das respostas HTTP públicas (`/api/chat` e rota de saúde `GET`).
- **Mensagens Amigáveis:** Erros de indisponibilidade, falha de rede ou etapa incompleta retornam exclusivamente mensagens claras para o usuário final, mantendo registros técnicos apenas nos logs do servidor (`console.error`) sem expor Secrets.
- **Arquitetura Multi-API Preservada:** Suporte mantido para `GROQ_API_KEY`, `GROQ_API_KEY_2`, `OPENROUTER_API_KEY`, `TOGETHER_API_KEY` e `CUSTOM_LLM_API_KEY` exclusivamente via Secrets do servidor, com prioridade, fallback, cooldown progressivo e visão multimodal real.

### 2. `index.html` (Estúdio Unificado, Interface Limpa e Correção de Sintaxe)
- **Correção Crítica de Sintaxe JS:** Corrigidas quebras de linha literais dentro de strings JavaScript em `applyTemplate3D`, `describeFileOps`, `applyFileOps`, `renderPreviewErrors` e `askAiToFixErrors`, além de aspas escapadas nos botões da lista de projetos.
- **Interface Pública Profissional:**
  - Removidos todos os nomes de provedores, campos de endpoint/URLs do Worker, painéis de diagnóstico técnico e mensagens internas.
  - Saudação inicial padronizada: *"Olá! Sou o assistente de criação de jogos da DNZ Games.AI. Descreva o jogo que você deseja criar e vamos construir juntos."*
  - Tratamento amigável para falhas de conexão e indisponibilidade temporária.
- **Estúdio com Prévia em Destaque e Chat Recolhível:**
  - O Estúdio abre diretamente como tela principal com a prévia do jogo em destaque e o chat de criação ao lado (ou abaixo no celular), com botão **`Ocultar chat` / `Abrir chat IA`** para aproveitar toda a largura da tela durante os testes.
  - Botão discreto **`▶ Testar jogo`** que expande o próprio espaço da prévia para tela cheia e exibe um único botão **`← Voltar ao Studio`**.
  - Abas organizadas para **Configurações**, **Cena** e **Arquivos** do projeto (permitindo visualizar, editar e excluir arquivos de cada projeto individualmente).
- **Jogabilidade 2D e 3D Aprimorada:**
  - Prévia 2D padrão atualizada com personagem articulado, ataque com espada, partículas de impacto, contagem de pontos, camadas de paralaxe e botões táteis.
  - Templates 3D articulados (`Cena 3D` e `Jogo 3D`) preservados com humanoides articulados, lobos quadrúpedes, cenário composto e controles móveis.

### 3. `dnz-fs.js` e `wrangler.toml`
- `dnz-fs.js` atualizado para a V2.4 mantendo aplicação atômica de arquivos, validação de caminhos/extensões, extração de planejamento visual (`json-plan`), auditoria estática de qualidade e montagem segura da prévia em `iframe`.
- `wrangler.toml` atualizado com instruções claras de configuração segura via Secrets.
