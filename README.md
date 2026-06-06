# 🌟 Arquitetando e Desenvolvendo uma Aplicação Serverless no Azure

Este repositório contém a documentação e a arquitetura de uma solução integrada e assíncrona baseada em serviços **Serverless da Microsoft Azure**. O objetivo principal do desenho é garantir escalabilidade, desacoplamento entre sistemas e persistência confiável de dados utilizando componentes nativos da nuvem.

---

## 📋 Visão Geral da Arquitetura

O fluxo foi desenhado seguindo as melhores práticas de sistemas distribuídos e orientados a eventos, mitigando gargalos de escrita e picos de acessos na camada de persistência.

O diagrama abaixo ilustra o ciclo de vida de uma requisição dentro da nossa infraestrutura:

```
[ Usuário ] ──(HTTP POST)──> [ Http Trigger Logic App ] ──> [ Fila (LogicApp) ]
                                                                   │
                                                                   ▼
[ Banco de Dados SQL ] <─── [ Fn SalvarSQL ] <───────────── [ Fn Ler Fila ]
```

---

## 🛠️ Componentes e Passo a Passo do Fluxo

### 1. Entrada de Dados (Client / Usuário)
* **Ação:** O usuário ou um sistema externo realiza uma requisição (ex: payload JSON via método `POST`) para um endpoint exposto publicamente.

### 2. Orquestração e Recepção (Http Trigger Logic App)
* **Componente:** **Azure Logic Apps**
* **Papel:** Atua como a porta de entrada da integração. O gatilho HTTP (`When an HTTP request is received`) valida o contrato do JSON recebido.
* **Vantagem:** Desenvolvimento low-code rápido para expor APIs, com alta capacidade de resiliência e conectores nativos.

### 3. Desacoplamento e Mensageria (Fila LogicApp)
* **Componente:** **Azure Queue Storage** ou **Azure Service Bus**
* **Papel:** A Logic App posta a mensagem diretamente em uma fila de mensageria controlada.
* **Vantagem:** Garante o **desacoplamento** completo da aplicação. Se o banco de dados ou as funções seguintes estiverem sob carga pesada, as mensagens ficam retidas com segurança na fila esperando o processamento, evitando perda de requisições do usuário.

### 4. Processamento Assíncrono (Fn Ler Fila)
* **Componente:** **Azure Functions (Trigger de Fila)**
* **Papel:** Uma função serverless é disparada automaticamente assim que novas mensagens chegam à fila. Ela lê o conteúdo, realiza as regras de negócio necessárias, limpezas ou transformações iniciais de dados.

### 5. Persistência de Dados (Fn SalvarSQL ➡️ SQL)
* **Componente:** **Azure Functions** combinada ao **Azure SQL Database**
* **Papel:** A mensagem processada é enviada para a subfunção de persistência (`Fn SalvarSQL`), responsável por abrir a conexão com o banco de dados de forma otimizada e executar os comandos de inserção (`INSERT`) na base SQL relacional.

---

## 🚀 Benefícios desta Abordagem

* **Escalabilidade Elástica:** Por ser um modelo 100% Serverless, todos os componentes escalam do zero a milhares de requisições simultâneas de forma automática.
* **Custo-Benefício (Pay-per-use):** Você só paga pelo tempo exato de execução das funções e pela quantidade de execuções na Logic App/Fila.
* **Tolerância a Falhas:** Caso ocorra algum erro na inserção do banco de dados, a mensagem pode retornar para uma fila de erros (*Dead-Letter Queue*), permitindo análise posterior sem impactar a experiência do usuário final.

---
---

### 👨‍💻 Expert

<p>
<img 
      align="left" 
      style="margin: 10px; width: 80px; border-radius: 50%;" 
      src="https://avatars.githubusercontent.com/u/52001930?s=400&u=fb999c966c5c652a8357cbede4b1112e79cbfe18&v=4" 
/>
    <p style="padding-top:25px">&nbsp&nbsp&nbsp Wagner Andrade<br>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/wsawebmaster">
    GitHub</a>&nbsp;|&nbsp;
    <a href="https://www.linkedin.com/in/
wsawebmaster">LinkedIn</a>
&nbsp;|&nbsp;
<a href="mailto:wsawebmaster@yahoo.com.br">
    Email</a>
  &nbsp;|&nbsp;
</p>
</p>
