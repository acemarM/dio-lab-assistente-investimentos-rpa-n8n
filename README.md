# Criando um Assistente de Investimentos com RPA e IA Generativa

## Descrição

Aprenda na prática como criar um fluxo de automação inteligente combinando técnicas de RPA (Robotic Process Automation) com workflows de IA no N8N.

Neste desafio, você vai construir um assistente de investimentos automatizado. O fluxo começa com a extração de dados de clientes em uma página web usando Python, passa pela orquestração de um workflow no N8N e termina com a geração de mensagens personalizadas para cada perfil de investidor.

O projeto foi pensado para ser simples e acessível, mesmo para quem está dando os primeiros passos em Python e automação. A ideia é que você entenda o conceito de RPA de forma leve e aplique tudo em um cenário realista do mercado financeiro.

## Objetivo do Projeto

Desenvolver um pipeline de automação que:

1. **Coleta dados de clientes** de uma página web simulada usando Python
2. **Processa as informações** através de um workflow no N8N
3. **Cruza perfis de investidor** com uma base de opções de investimento
4. **Gera mensagens personalizadas** para cada cliente

Ao final, você terá um sistema funcional que demonstra como empresas do setor financeiro podem automatizar a comunicação com clientes de forma inteligente.

## Arquitetura do Projeto

```mermaid
flowchart LR
  %% Pipeline RPA + N8N + IA (máx. 7 caixinhas)

  subgraph GH["GitHub Pages"]
    A["Clientes<br>(docs/index.html)"]
    E["Investimentos (docs/data.csv)"]
  end

  subgraph PY["RPA (Python)"]
    B["Extrair Clientes"]
  end

  subgraph N8["N8N (Workflow)"]
    C["Webhook<br>(Entrada)"]
    D["Cruzar Dados<br>(Clientes x Investimentos)"]
    M["Gerar Mensagem<br>(Template/LLM)"]
    C --> D --> M
  end

  subgraph OUT["Saída"]
    O["Mensagens Personalizadas"]
  end

  A <-->|HTTP| B --> C
  E <-->|HTTP| D
  M --> O

  %% Estilos
  classDef source fill:#E3F2FD,stroke:#1E88E5,stroke-width:1px,color:#0D47A1;
  classDef rpa fill:#E8F5E9,stroke:#43A047,stroke-width:1px,color:#1B5E20;
  classDef n8n fill:#FFF3E0,stroke:#FB8C00,stroke-width:1px,color:#E65100;
  classDef out fill:#FCE4EC,stroke:#D81B60,stroke-width:1px,color:#880E4F;

  class A,E source;
  class B rpa;
  class C,D,M n8n;
  class O out;

```

## Tecnologias e Ferramentas

O projeto utiliza ferramentas gratuitas e acessíveis, organizadas conforme cada etapa do fluxo:

| Etapa | Ferramenta | Função |
|-------|-----------|--------|
| Hospedagem | GitHub Pages | Servir a página de clientes e o CSV de investimentos |
| Extração (RPA) | Python + BeautifulSoup | Coletar dados dos clientes via web scraping |
| Orquestração | N8N | Processar dados, cruzar perfis e gerar mensagens |
| Geração com IA | Agente de IA no N8N | Criar mensagens personalizadas com LLM (desafio extra) |

Além dessas, você pode usar IAs generativas como **Gemini**, **Claude** ou **ChatGPT** como copilotos para auxiliar na escrita de código e tirar dúvidas ao longo do desenvolvimento.

## Roteiro do Desafio

### Etapa 1: Entenda o Projeto

Antes de começar, explore o repositório base que já contém a estrutura inicial:

1. **Página de Clientes (`docs/index.html`):** Uma página HTML hospedada no GitHub Pages com uma lista de clientes fictícios contendo nome, email, saldo e perfil de investidor (Conservador, Moderado ou Arrojado). Disponível online [neste link](https://digitalinnovationone.github.io/dio-lab-assistente-investimentos-rpa-n8n).
2. **Dados de Investimentos (`docs/data.csv`):** Um arquivo CSV também hospedado no GitHub Pages com opções de investimento organizadas por perfil. Disponível online [neste link](https://digitalinnovationone.github.io/dio-lab-assistente-investimentos-rpa-n8n/data.csv).
3. **Script de RPA (`src/extrair_clientes.ipynb`):** Um notebook Python que acessa a página de clientes e extrai os dados da tabela usando BeautifulSoup.

> 🤖 **Por que o script é considerado RPA?** Ele faz exatamente o que um humano faria manualmente: abre uma página, lê os dados de uma tabela e os envia para outro sistema. A diferença é que o "robô" (código) executa isso automaticamente. Essa abordagem é útil quando não existe uma API disponível ou quando precisamos integrar sistemas legados.

### Etapa 2: Configure o Ambiente

1. Faça um **fork** do repositório base para sua conta do GitHub
2. Crie uma conta no [N8N Cloud](https://n8n.io/) ou instale localmente
3. Abra o notebook `src/extrair_clientes.ipynb` no [Google Colab](https://colab.research.google.com/) e execute para entender o fluxo de extração

> 💡 **Atenção:** O script já extrai os dados, mas o envio ao N8N está comentado (`TODO`). Você vai configurar a URL do Webhook após criá-lo na próxima etapa.

### Etapa 3: Desenvolva o Workflow no N8N

Este é o coração do desafio! Monte um fluxo que:

1. Receba os dados dos clientes via Webhook (copie a URL gerada e configure no script Python)
2. Leia o arquivo `docs/data.csv` com as opções de investimento
3. Cruze o perfil de cada cliente com a opção adequada
4. Gere uma mensagem de recomendação para cada cliente

### Etapa 4 (MVP): Mensagens Estáticas

Para a versão mínima, use templates de mensagem fixos baseados no perfil:

- **Conservador:** Foco em renda fixa e segurança
- **Moderado:** Mix equilibrado entre renda fixa e variável
- **Arrojado:** Ênfase em ações e maior potencial de retorno

### Etapa 5 (Desafio): Integração com IA Generativa

Conecte o Agente de IA do N8N a um modelo como Gemini ou GPT para:

- Analisar o contexto do cliente (saldo, perfil)
- Gerar mensagens únicas e personalizadas
- Criar recomendações mais inteligentes e humanizadas

## Entregáveis

### MVP (Mínimo Viável)

- [ ] Repositório forkado com o workflow N8N implementado
- [ ] Workflow N8N exportado (`n8n/workflow.json`) com mensagens estáticas
- [ ] Script de RPA integrado ao Webhook do N8N
- [ ] Print ou vídeo demonstrando o fluxo funcionando de ponta a ponta

### Desafio Completo

- [ ] Todos os itens do MVP
- [ ] Integração com Agente de IA no N8N
- [ ] Mensagens geradas dinamicamente via LLM
- [ ] Documentação explicando as decisões técnicas

## Estrutura do Repositório

```
📁 dio-lab-assistente-investimentos-rpa-n8n/
├── 📄 README.md
├── 📁 src/
│   └── 📄 extrair_clientes.ipynb   # ✅ Notebook Python (já implementado, falta só o TODO)
├── 📁 n8n/
│   └── 📄 workflow.json            # 🎯 Seu desafio: exportar o workflow aqui
└── 📁 docs/
    ├── 📄 index.html               # ✅ Página de clientes (já implementado)
    └── 📄 data.csv                 # ✅ Opções de investimento (já implementado)
```

## Prompts Úteis para Copilotos de IA

| Tarefa | Sugestão de Prompt |
|--------|-------------------|
| Gerar dados fictícios | "Crie 10 clientes fictícios com nome, email, saldo e perfil de investidor em JSON" |
| Entender código | "Explique o que faz a biblioteca BeautifulSoup em Python" |
| Debugar erros | "Meu script Python está dando erro X, o que pode ser?" |
| Montar workflow | "Como configuro um webhook no N8N para receber dados JSON?" |

## Referências

- [Documentação do N8N](https://docs.n8n.io/)
- [BeautifulSoup: Web Scraping com Python](https://realpython.com/beautiful-soup-web-scraper-python/)
- [GitHub Pages: Guia Rápido](https://pages.github.com/)

---

**Bons estudos e mãos à obra** 🚀

Se tiver dúvidas, lembre-se: a melhor forma de aprender é experimentando. Erre, corrija e celebre cada pequena vitória no caminho.

---

## Observação — Solução Implementada (11 Nós no n8n + Groq + Gmail)

Além da estrutura base do desafio, este repositório contém o fluxo completo e funcional em `rpa/workflow-investimentos-n8n.json`, integrando RPA em Python, tratamento de CSV, IA Generativa via Groq e envio automático de e-mails via Gmail.

### Arquitetura do Fluxo (11 Nós)

1. **Webhook (`POST /Clientes`)**: Recebe a lista de clientes (`nome`, `email`, `saldo`, `perfil`) enviada pelo script RPA.
2. **HTTP Request**: Busca o arquivo `docs/data.csv` diretamente do repositório com os produtos de investimento, aporte mínimo e rentabilidade.
3. **Code in JavaScript**: Converte o CSV binário em JSON estruturado e normaliza o valor mínimo para formato numérico.
4. **Merge**: Combina a lista de clientes do Webhook com os produtos de investimento carregados do CSV.
5. **Code in JavaScript1**: Cruza o perfil e o saldo de cada cliente com o produto correspondente e verifica elegibilidade (`saldo_ok` ou `saldo_insuficiente`).
6. **Split Out**: Separa o array `resultados` para processar cada cliente individualmente.
7. **HTTP Request1 (Groq API)**: Envia os dados do cliente e do investimento recomendado para o modelo `openai/gpt-oss-120b` na Groq, retornando `subject`, `text_body` e `html_body` em JSON.
8. **Code in JavaScript2**: Interpreta o JSON gerado pela IA e estrutura os dados finais para o envio.
9. **If (Regex)**: Valida se o campo `to` (`{{ $json.to }}`) contém um endereço de e-mail válido antes do disparo.
10. **Send a message (Gmail)**: Envia o e-mail personalizado em HTML para o destinatário validado.
11. **Respond to Webhook**: Retorna status HTTP `200` com todos os itens processados ao final da execução.

### Como Importar e Testar no n8n

1. **Importar o fluxo**: No n8n, clique em **...** → **Import from File...** e selecione `rpa/workflow-investimentos-n8n.json`.
2. **Configurar a API da Groq**: Abra o nó **HTTP Request1**, vá até o cabeçalho `Authorization` e substitua `SUA_CHAVE_GROQ_AQUI` pela sua chave da Groq (`Bearer gsk_...`).
3. **Conectar o Gmail**: Abra o nó **Send a message** e selecione a sua credencial OAuth2 do Gmail.
4. **Ativar e executar**: Ative o workflow no n8n e execute o notebook `rpa/extrair_clientes.ipynb` (apontando a URL do Webhook) ou envie um `POST` para `/webhook/Clientes`.


### Passo a Passo Simplificado (Montando Nó por Nó no n8n)

Crie um novo workflow no n8n e vá adicionando e ligando os nós nesta ordem:

* **1º — Webhook (entrada dos dados do RPA)**
  * Adicione o nó **Webhook**.
  * Configure **HTTP Method** como `POST`, **Path** como `Clientes` e **Respond** (`responseMode`) como `Using 'Respond to Webhook' Node`.
  * Esse nó terá **duas saídas**: ligue uma para o **HTTP Request** (2º nó) e a outra para a **entrada superior (index 0)** do **Merge** (4º nó).

* **2º — HTTP Request (buscar a tabela `data.csv`)**
  * Adicione o nó **HTTP Request** ligado à saída do **Webhook**.
  * Em **Method**, deixe `GET`; em **URL**, cole `https://raw.githubusercontent.com/acemarM/dio-lab-assistente-investimentos-rpa-n8n/main/docs/data.csv`.
  * Em **Options → Response → Response Format**, escolha **File** (para o arquivo vir em binário).
  * Ligue a saída dele ao **Code in JavaScript** (3º nó).

* **3º — Code in JavaScript (converter CSV em JSON)**
  * Adicione o nó **Code** ligado ao **HTTP Request** e cole o código que lê o binário `data`, separa as colunas do CSV, converte `minimo` para número e retorna `{ investimentos }`.
  * Ligue a saída dele à **entrada inferior (index 1)** do **Merge** (4º nó).

* **4º — Merge (juntar clientes + investimentos)**
  * Adicione o nó **Merge** recebendo o **Webhook** na entrada 0 e o **Code in JavaScript** na entrada 1.
  * Configure **Mode** como `Combine` e **Combine by** como `Combine By Position`.
  * Ligue a saída dele ao **Code in JavaScript1** (5º nó).

* **5º — Code in JavaScript1 (cruzar perfil e saldo com o produto)**
  * Adicione o segundo nó **Code** ligado ao **Merge**.
  * Cole a lógica que lê `clientes` e `investimentos`, converte o saldo (`R$ ...`) para número, escolhe o produto compatível com o `perfil`, marca `saldo_ok` ou `saldo_insuficiente` e monta o array `resultados`.
  * Ligue a saída dele ao **Split Out** (6º nó).

* **6º — Split Out (separar um item por cliente)**
  * Adicione o nó **Split Out** ligado ao **Code in JavaScript1**.
  * Em **Field To Split Out**, digite `resultados` para que cada cliente siga separado para a IA e para o envio de e-mail.
  * Ligue a saída dele ao **HTTP Request1** (7º nó).

* **7º — HTTP Request1 (gerar e-mail com a Groq)**
  * Adicione outro nó **HTTP Request** ligado ao **Split Out**.
  * Configure **Method** como `POST` e **URL** como `https://api.groq.com/openai/v1/chat/completions`.
  * Em **Header Parameters**, adicione `Authorization` com o valor `Bearer SUA_CHAVE_GROQ_AQUI` (substituindo pela sua chave da Groq).
  * Em **Body**, marque **JSON**, use o modelo `openai/gpt-oss-120b`, ative `response_format` tipo `json_object` e envie o prompt pedindo `subject`, `text_body` e `html_body` com os dados do cliente.
  * Ligue a saída dele ao **Code in JavaScript2** (8º nó).

* **8º — Code in JavaScript2 (ler a resposta da IA e montar o e-mail)**
  * Adicione o terceiro nó **Code** ligado ao **HTTP Request1**.
  * Cole o código que faz `JSON.parse` na resposta da Groq (removendo possíveis marcas ` ```json `) e monta `{ to, subject, text_body, html_body, meta }` usando o e-mail do item correspondente no **Split Out**.
  * Ligue a saída dele ao nó **If** (9º nó).

* **9º — If (validar o e-mail por Regex)**
  * Adicione o nó **If** ligado ao **Code in JavaScript2**.
  * Configure a condição comparando `{{ $json.to }}` com a expressão regular `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$` (operação **Regex**).
  * Ligue a saída **True** ao **Send a message** (10º nó).

* **10º — Send a message / Gmail (enviar o e-mail)**
  * Adicione o nó **Gmail** (**Send a message**) ligado à saída **True** do **If** e conecte sua conta Gmail.
  * Preencha **To** com `={{ $json.to }}`, **Subject** com `={{ $json.subject }}` e **Message** com `={{ $json.html_body }}`.
  * Ligue a saída dele ao **Respond to Webhook** (11º nó).

* **11º — Respond to Webhook (encerrar com resposta HTTP 200)**
  * Adicione o nó **Respond to Webhook** ligado ao **Send a message**.
  * Configure **Respond With** como `All Incoming Items` e **Response Code** como `200`.

> **Dica:** Se preferir pular a montagem manual de nó por nó, basta importar o arquivo `rpa/workflow-investimentos-n8n.json` no n8n e configurar apenas a sua chave da Groq e a credencial do Gmail.