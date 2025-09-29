### **1. Explorar Direitos por Tema**

**User Story:**
Como um usuário, eu quero clicar no menu "Explorar por Tema" para visualizar os direitos trabalhistas organizados por categorias do dia a dia.

**Critérios de Aceitação:**

* Dado que o usuário está na tela inicial.
* Quando o usuário clica no menu "Explorar por Tema".
* Então o sistema deve exibir uma lista de categorias (ex: Férias, Jornada, Salário, Demissão).
* E mensagens de erro devem ser exibidas se houver algum problema ao carregar os dados.

**Tarefas de Desenvolvimento:**

1. Desenvolvimento da Tela de Categorias

   * Criar a estrutura básica da Tela de Categorias.
   * Implementar a listagem de categorias disponíveis.
   * Adicionar botão de seleção de categoria.

2. Desenvolvimento da Tela de Lista de Direitos

   * Criar a estrutura básica da Tela de Lista.
   * Implementar a exibição dos direitos de acordo com a categoria selecionada.

3. Lógica de Navegação e Interação

   * Conectar o clique em uma categoria → abrir lista de direitos.
   * Implementar passagem de dados entre telas (categoria → lista).

4. Tratamento de Erros

   * Identificar falhas no carregamento de categorias ou direitos.
   * Exibir mensagens claras de erro.
   * Garantir que a navegação não quebre em caso de erro.

---

### **2. Visualizar Detalhe de um Direito**

**User Story:**
Como um usuário, eu quero clicar em um direito trabalhista para visualizar informações detalhadas em linguagem simples.

**Critérios de Aceitação:**

* Dado que o usuário está na tela de lista de direitos.
* Quando o usuário clica em um item.
* Então o sistema deve exibir a Tela de Detalhes com resumo + link para o artigo oficial da CLT.
* E deve permitir salvar o item nos favoritos.

**Tarefas de Desenvolvimento:**

1. Desenvolvimento da Tela de Detalhes

   * Criar a estrutura básica da Tela de Detalhes.
   * Implementar exibição do título, resumo e link oficial.
   * Adicionar botão “Salvar nos Favoritos”.

2. Lógica de Navegação e Interação

   * Implementar navegação da lista para o detalhe.
   * Garantir a passagem correta das informações do item selecionado.

3. Função de Favoritar

   * Implementar lógica para salvar o direito em “Favoritos”.
   * Exibir feedback (ex: mensagem de sucesso).

4. Tratamento de Erros

   * Tratar falha ao carregar os detalhes.
   * Exibir mensagens de erro claras ao usuário.

---

### **3. Acessar Direitos Favoritos**

**User Story:**
Como um usuário, eu quero acessar meus direitos favoritos para visualizar rapidamente as informações que salvei.

**Critérios de Aceitação:**

* Dado que o usuário está na tela inicial.
* Quando o usuário clica no menu “Favoritos”.
* Então o sistema deve exibir a lista de direitos salvos.
* E deve permitir acessar novamente a Tela de Detalhes.

**Tarefas de Desenvolvimento:**

1. Desenvolvimento da Tela de Favoritos

   * Criar a estrutura básica da Tela de Favoritos.
   * Implementar listagem de direitos salvos.

2. Lógica de Navegação e Interação

   * Conectar o clique em um item → abrir novamente a Tela de Detalhes.

3. Tratamento de Erros

   * Tratar caso o usuário ainda não tenha favoritos.
   * Exibir mensagem informativa (ex: “Você ainda não salvou nenhum direito”).

---

### **4. Ferramenta Rápida – Simulador de Férias (MVP apenas 1 ferramenta)**

**User Story:**
Como um usuário, eu quero usar a ferramenta de Simulador de Férias para calcular aproximadamente quanto vou receber nas férias.

**Critérios de Aceitação:**

* Dado que o usuário está na tela inicial.
* Quando o usuário clica no menu “Ferramentas Rápidas” → “Simulador de Férias”.
* Então o sistema deve exibir um formulário simples (salário mensal + tempo de trabalho).
* E deve calcular o valor aproximado das férias.

**Tarefas de Desenvolvimento:**

1. Desenvolvimento da Tela do Simulador de Férias

   * Criar a estrutura básica da Tela do Simulador.
   * Implementar campos de entrada: salário e tempo de trabalho.
   * Adicionar botão “Calcular”.

2. Lógica de Cálculo

   * Implementar fórmula simples de cálculo (salário + 1/3 constitucional).
   * Exibir resultado na tela.

3. Tratamento de Erros

   * Validar entradas do usuário (ex: campos vazios, valores inválidos).
   * Exibir mensagens de erro adequadas.
