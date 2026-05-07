#  Jarvis: Modos de Interação (Ask, Edit, Plan, Agent e Study)

![dio/me](https://img.shields.io/badge/dio-me-ff2d55)
![IA](https://img.shields.io/badge/IA-Assistente%20Inteligente-blue)
![Prompt](https://img.shields.io/badge/Prompt-engineering-yellow)

Este repositório documenta a implementação do **Jarvis**, um assistente de Inteligência Artificial integrado ao fluxo de desenvolvimento de software. O objetivo principal é otimizar a produtividade através da automação de tarefas repetitivas e geração assistida de código, permitindo que a engenharia foque em arquitetura, segurança e lógica de negócio de alto nível.

A estratégia foca na redução drástica do ciclo de entrega (*lead time*) e na elevação da qualidade técnica, utilizando o Jarvis como um copiloto estratégico para validação de hipóteses e mitigação de erros operacionais.

Abaixo, detalho os diferentes **modos de interação** para otimizar esse workflow:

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
