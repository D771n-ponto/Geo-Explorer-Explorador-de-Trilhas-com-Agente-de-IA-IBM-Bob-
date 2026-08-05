# 🌍 Geo-Explorer: Explorador de Trilhas com Agente de IA (IBM Bob)

O **Geo-Explorer** é uma solução interativa via linha de comando (CLI) projetada para auxiliar estudantes na exploração de trilhas de conhecimento, geração de desafios práticos e emissão de certificados fictícios.

O projeto foi concebido e arquitetado com o apoio do **IBM Bob**, atuando como agente de IA colaborativo no desenvolvimento de software, estrutura de dados e documentação.

---

## 🤖 Papel do IBM Bob no Desenvolvimento

Durante o ciclo de vida do projeto, o **IBM Bob** foi utilizado como agente inteligente para:
* **Modelagem de Dados:** Estruturação do esquema JSON de trilhas, módulos e desafios.
* **Geração de Lógica:** Construção dos scripts de resposta aos comandos `trilha`, `desafio` e `certificado`.
* **Prototipagem de Servidor MCP:** Mapeamento da arquitetura de integração via protocolo MCP (Model Context Protocol).
* **Documentação & Testes:** Apoio no detalhamento dos casos de teste e guia de execução.

---

## 🚀 Comandos Principais

* **`trilha <tecnologia>`**: Apresenta o plano de estudos detalhado.
* **`desafio <tecnologia>`**: Gera um desafio de código conforme o nível.
* **`certificado <tecnologia>`**: Cria um certificado fictício de conclusão.

---

## 🛠️ Tecnologias e Arquitetura

* **Node.js** (Execução local da CLI)
* **JSON** (Base estática de trilhas e desafios)
* **IBM Bob** (Agente de IA para engenharia do projeto)
* **Protocolo MCP** (Conceito de integração com ferramentas de IA)

---

## 📂 Como Executar o Projeto


1.Entre no diretório:

Bash
cd geo-explorer

1. Clone o repositório:
   ```bash
   git clone [https://github.com/seu-usuario/geo-explorer.git](https://github.com/seu-usuario/geo-explorer.git)

2.Teste os comandos gerados com o apoio do agente:

```Bash
node src/index.js trilha javascript
node src/index.js desafio javascript
node src/index.js certificado javascript
````

🧠 Aprendizados e Considerações
A experiência de utilizar o IBM Bob como agente de suporte demonstrou o potencial da IA generativa no auxílio ao fluxo de desenvolvimento (Developer Experience). A solução final foi empacotada de forma autônoma para garantir portabilidade e execução simples em qualquer ambiente Node.js.

Desenvolvido por Danielle Costa no Bootcamp DIO / IBM. 🚀




