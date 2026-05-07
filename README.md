#  Jarvis: Modos de Interação (Ask, Edit, Plan, Agent e Study)

![dio/me](https://img.shields.io/badge/dio-me-ff2d55)
![IA](https://img.shields.io/badge/IA-Assistente%20Inteligente-blue)
![Prompt](https://img.shields.io/badge/Prompt-engineering-yellow)

Este repositório contém o framework de instruções do **Jarvis**, um assistente de Inteligência Artificial especializado para engenharia de software. O foco aqui é o **Prompt Engineering**: um conjunto de diretrizes de sistema que definem comportamentos específicos para diferentes fases do ciclo de desenvolvimento.

O Jarvis atua como um copiloto estratégico para validação de hipóteses, arquitetura e implementação assistida, otimizado para o ecossistema **Python 3.10+**.

### 🚀 Como utilizar

Para integrar o Jarvis ao seu fluxo de trabalho, siga estes passos:

1.  **Escolha o Modo:** Identifique qual dos modos de interação (Ask, Edit, Plan, Agent, Study) se alinha melhor com sua necessidade atual.
2.  **Copie o Prompt:** Abra o arquivo `.md` correspondente ao modo escolhido na pasta `/prompts`.
3.  **Cole nas Instruções de Sistema:** Cole o conteúdo do prompt diretamente nas "Instruções Personalizadas" (Custom Instructions) do seu LLM (Large Language Model) preferido, como GitHub Copilot, ChatGPT, Gemini, etc.
4.  **Interaja:** Comece a conversar com a IA, que agora estará configurada com a personalidade e as regras do Jarvis para aquele modo específico.

---

Abaixo, detalho cada um dos **modos de interação** para otimizar seu workflow:

---

# 🔍 Modo: Ask
O modo **Ask** é focado em extração de conhecimento e diagnóstico, **sem alterar o código**. Você pode consultar o Jarvis sobre arquivos específicos, exceções, lógica de funções ou conceitos de engenharia.

O Jarvis analisa o contexto global do projeto e responde como um **mentor técnico**, fornecendo clareza sobre o "porquê" das coisas. **Nenhuma modificação é aplicada** — apenas análise e explicação.

📄 **Prompt:** [prompts/prompt-ask.md](prompts/prompt-ask.md)

---

# 🛠️ Modo: Edit
O modo **Edit** é a ferramenta de refatoração direta. Você aponta um trecho ou arquivo, descreve a necessidade, e o Jarvis aplica a modificação cirurgicamente.

Ideal para:
- refactors
- ajustes de lógica
- melhoria de performance
- mudança de estilo
- conversão de linguagem
- adicionar logs
- tratar erros

Aqui o foco é: **“pegue isso que já existe e transforme”**.

📄 **Prompt:** [prompts/prompt-edit.md](prompts/prompt-edit.md)

---

# 🧭 Plan
Quando você pede algo mais complexo, o Copiloto pode entrar em um modo de **planejamento**, onde ele **pensa e descreve os passos antes de sair codando**.

Ele:
- divide o problema em etapas
- explica o que vai fazer
- só depois executa

Isso é muito útil para **mudanças grandes**, **novas features** ou quando você quer **validar a abordagem** antes de mexer no código.

📄 **Prompt:** [prompts/prompt-plan.md](prompts/prompt-plan.md)

---

# 🤖 Agent
O **Agent** é o modo mais “autônomo”. Ele pode **navegar pelo projeto**, **criar arquivos**, **modificar múltiplos pontos** e **manter contexto entre passos**, como se fosse um dev júnior trabalhando com você.

Você dá um objetivo (ex.: “implemente login com JWT”) e ele decide o que precisa ser feito em vários arquivos para chegar lá.

📄 **Prompt:** [prompts/prompt-agent.md](prompts/prompt-agent.md)

---

# 📚 Study
O modo **Study** é focado em **aprendizado ativo**, não só em chegar à resposta ou ao código final.

Em vez de simplesmente explicar ou executar, ele:
- ensina e guia o raciocínio
- destaca conceitos e trade-offs
- faz perguntas reflexivas
- avança em progressão gradual de dificuldade

Funciona quase como um **tutor particular**.

📄 **Prompt:** [prompts/prompt-study.md](prompts/prompt-study.md)

---

# 🧠 Resumo mental rápido
- **Ask** → entender  
- **Plan** → planejar antes de agir  
- **Edit** → mudar código  
- **Agent** → executar tarefas grandes sozinho  
- **Study** → entendimento ativo  
