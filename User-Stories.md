## **1. Artigos CLT (Lei + Versão Simplificada)**

**User Story:**
Como um usuário, eu quero acessar os artigos da CLT organizados por temas do dia a dia para entender meus direitos de forma simples e acessível.

**Critérios de Aceitação:**

* Dado que o usuário está na tela inicial.
* Quando ele clica no card “Artigos CLT”.
* Então deve ver uma lista de categorias (ex: Férias, Jornada, Rescisão etc.).
* Quando selecionar uma categoria, deve visualizar:

  * O artigo da CLT correspondente (“lei seca”).
  * Um botão ou aba “Versão Simplificada”, que exibe o mesmo artigo explicado em linguagem acessível.
* E o sistema deve exibir mensagens claras caso não consiga carregar os artigos.

**Tarefas de Desenvolvimento:**

1. Criar tela de listagem de categorias de direitos.
2. Implementar navegação: categoria → lista de artigos.
3. Criar tela de artigo com abas/alternância: “Lei Seca” e “Versão Simplificada”.
4. Adicionar tratamento de erros de carregamento de conteúdo.

---

## **2. FAQ + Chatbot Trabalhista (IA com base na CLT)**

**User Story:**
Como um usuário, eu quero acessar um FAQ com perguntas frequentes e também um chatbot inteligente para tirar minhas dúvidas específicas sobre a CLT, recebendo respostas confiáveis e fáceis de entender.

**Critérios de Aceitação:**

* Dado que o usuário está na tela inicial.
* Quando ele clica no card “Dúvidas Frequentes”.
* Então deve ver uma lista de perguntas no formato Accordion (abrir/fechar).
* Quando clicar em uma pergunta, deve ver a resposta correspondente.
* E deve haver um botão “Falar com o Chatbot Trabalhista”.
* Ao abrir o chatbot, o usuário deve poder:

  * Digitar sua dúvida em linguagem natural.
  * Receber resposta baseada na CLT.
  * Obter explicação em linguagem acessível.
* Se o chatbot não conseguir responder, deve exibir uma mensagem amigável (“Desculpe, não consegui responder agora. Tente novamente mais tarde”).

**Tarefas de Desenvolvimento:**

1. Criar tela de FAQ com Accordion para perguntas/respostas.
2. Implementar botão de acesso ao chatbot.
3. Criar interface do chat (campo de texto, botão enviar, área de mensagens).
4. Integrar o chatbot com motor de IA treinado na CLT.
5. Implementar tratamento de erros no FAQ e no chatbot.

---

## **3. Quando devo procurar meus direitos (cenários práticos + provas + advogado público)**

**User Story:**
Como um usuário, eu quero ver exemplos práticos de situações trabalhistas em que devo procurar meus direitos, com orientações sobre provas e onde buscar ajuda, para me sentir seguro em agir.

**Critérios de Aceitação:**

* Dado que o usuário está na tela inicial.
* Quando ele clica no card “Quando devo procurar meus direitos”.
* Então deve ver uma lista de situações comuns (ex: salário atrasado, assédio, falta de assinatura na carteira, negativa de direitos da gestante).
* Ao clicar em uma situação, deve abrir:

  * Descrição simples do problema.
  * Quais provas são recomendadas (holerite, prints, testemunhas etc.).
  * Informação de onde buscar ajuda gratuita (Defensoria, sindicato, Ministério do Trabalho).
* E mensagens de erro devem aparecer caso o conteúdo não esteja disponível.

**Tarefas de Desenvolvimento:**

1. Criar tela de listagem de cenários práticos.
2. Implementar detalhamento do cenário: descrição + provas recomendadas.
3. Adicionar sessão de contatos úteis (advogado público, defensoria, sindicato etc.).
4. Implementar tratamento de erros de carregamento de conteúdo.

