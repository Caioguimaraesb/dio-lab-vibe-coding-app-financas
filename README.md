# 💸 FinancIA - App de Organização de Finanças Pessoais com Vibe Coding

O FinancIA é um assistente pessoal de finanças projetado para eliminar a complexidade de planilhas e formulários manuais. Através de uma interface baseada em Linguagem Natural, o usuário organiza sua vida financeira apenas conversando com o sistema.


PRD Refinado no Gemini, enviado ao Lovable:

```
Crie um app de finanças pessoais fácil de usar chamado FinancIA. O foco principal é a entrada de dados simplificada via chat e processamento de linguagem natural em Português-BR.

1. Estrutura de Dados e Persistência:

Configure tabelas no Supabase para transactions (description, amount, type, category, date) e goals (name, target_amount, current_amount).

2. Interface Mobile-First com Navegação por Abas:

Aba Chat: Input de texto fixo na parte inferior. O sistema deve extrair dados de frases naturais como "Gastei 50 com Uber" ou "Recebi 3000 de salário", salvar no banco e confirmar o registro com uma mensagem simples. Exiba um card superior com uma dica de economia baseada no saldo.

Aba Dashboard: Cards com Saldo Total, Receitas e Despesas. Inclua um grafico de rosca para gastos por categoria usando a biblioteca Recharts.

Aba Metas: Lista de cards com barras de progresso lineares. Permita criar metas via chat ou por um botão de ação.

3. Design e UX:

Estetica minimalista, limpa e profissional usando Tailwind CSS. Use cores suaves como Slate e Indigo.

IMPORTANTE: O Dashboard e as Metas devem atualizar automaticamente assim que uma transação for inserida no chat, sem precisar recarregar a página.

```

Interações com o Lovable:
  > O prompt foi gerado com a ajuda do Gemini com a intenção de ser objetivo e economizar os créditos disponiveis no Lovable, em virtude de estamos utilizando a versão gratuida (5 créditos).
  > Todo o conteúdo do App foi gerado com uma unica interação (prompt) no Lovable.

Resultado final no Lovable: https://financ-ia.lovable.app

<img width="500" height="633" alt="image" src="https://github.com/user-attachments/assets/f864c2da-aee9-4c76-ac62-33e5fe16d42a" />

<img width="524" height="641" alt="image" src="https://github.com/user-attachments/assets/7c34bb30-cd79-4a95-a70e-b106a119e1ea" />

<img width="516" height="643" alt="image" src="https://github.com/user-attachments/assets/f8a36c9d-81a8-49e8-98d9-18948890176e" />



## Funcionalidades do aplicativo

### 1. Registro por Linguagem Natural
* **Input Conversacional:** Registro de receitas e despesas através de um campo de texto intuitivo na tela inicial.
* **Extração de Dados:** Identificação de valores, descrições e categorias de forma automática a partir da frase digitada.
* **Confirmação de Registro:** O assistente processa a informação e retorna uma mensagem de confirmação para validar o lançamento.


### 2. Dashboard de Inteligência Visual
* **Visão Consolidada:** Cards de leitura rápida apresentando Saldo Total, Receitas e Despesas do período.
* **Gráficos de Consumo:** Gráfico de rosca que classifica as transações por categoria, facilitando a análise de padrões de gastos.
* **Sincronização Imediata:** Os dados do dashboard são atualizados automaticamente assim que uma nova transação é enviada no chat.


### 3. Planejamento e Metas
* **Acompanhamento de Objetivos:** Cards dedicados para metas financeiras como reserva de emergência ou investimentos.
* **Barras de Progresso:** Indicadores que mostram a evolução percentual e o valor restante para atingir cada objetivo.


### 4. Persistência de Dados
* **Banco de Dados:** Integração com Supabase para armazenamento seguro de todas as transações e metas cadastradas.
* **Continuidade:** Os dados permanecem salvos e acessíveis mesmo após o encerramento da sessão ou atualização da página.


### 5. Interface (UI/UX)
O design foi construído com foco em clareza e eficiência:
* **Mobile-First:** Layout totalmente responsivo e otimizado para dispositivos móveis.
* **Navegação Estruturada:** Menu de acesso rápido dividindo o app entre Chat, Dashboard e Metas.
* **Identidade Visual:** Estética minimalista utilizando a biblioteca Tailwind CSS com paleta de cores profissional (Slate e Indigo).




## Reflexão:
### O que funcionou bem? 
Tela inicial de cadastro de usuário, recurso de inclusão de receitas, despesas e criação de meta pelo chat. Criação de metas através de botões. Dashboard atualiza automaticamente.
### O que não funcionou como o esperado? 
Houve uma limitação na hora de atualizar o progresso das metas. Não foi corrigido tendo em vista limitação de créditos do plano gratuito do Lovable. 
### O que aprendeu sobre conversar com IAs? 
É bem semelhante a conversar com uma pessoa "de verdade", contudo, com uma grande base de conhecimento, mas, é necessário ter cuidado com as "alucinações".
