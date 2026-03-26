<div align="center">
  <h1>🤖 AI Chatbot Orchestrator System</h1>
  <p><strong>Um Sistema Inteligente de Orquestração de Conversas e Atendimento via WhatsApp</strong></p>
  
  <p>
    <img src="https://img.shields.io/badge/Python-3.11+-blue.svg" alt="Python Version" />
    <img src="https://img.shields.io/badge/FastAPI-0.103+-009688.svg" alt="FastAPI" />
    <img src="https://img.shields.io/badge/MongoDB-NoSQL-47A248.svg" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Redis-Cache-DC382D.svg" alt="Redis" />
    <img src="https://img.shields.io/badge/Groq-Llama_3-F5A742.svg" alt="Groq Llama 3" />
  </p>
</div>

---

## 📖 Sobre o Projeto

Este projeto é um **Sistema de Orquestração de Atendimento via Chatbot** de nível de produção (SaaS ready), focado em automatizar interações de clientes no WhatsApp de forma natural, inteligente e resiliente.

Desenvolvido para lidar com cenários reais de atendimento comercial (ex: restaurantes, e-commerces, agendamentos), ele combina o poder de **LLMs (Large Language Models)** de alta velocidade via Groq com uma **Máquina de Estados de Conversação (State Machine)**, garantindo que o fluxo não se perca, os pedidos sejam exatos e as respostas sejam extremamente fluidas e rápidas.

Esse motor híbrido batizado de *Universal Engine* permite que o bot interaja e deduza de forma inteligente as intenções do usuário (adicionar itens fora de ordem, cancelar pedidos, tirar dúvidas ao meio da compra) sem nunca perder o contexto principal da transação.

---

## 🚀 Principais Features

- **🧠 Universal Conversation Engine**: Um orquestrador avançado que funde Processamento de Linguagem Natural (LLM) direto a um State Machine Builder configurável. 
- **🛒 Resolução de Pedidos (Order Taking)**: Captação assíncrona de itens, verificação de menu, sugestão de *up-sell*, coleta de endereços e opções de pagamento em um fluxo conversacional fluido livre de "loops" rígidos do passado.
- **🏢 Multi-Tenant (SaaS Architecture)**: Desenvolvido para abrigar múltiplos "Agentes" na mesma base. Cada empresa ou negócio possui suas próprias configurações, base de conhecimento (Knowledge Base), tom de voz (Persona) e horário de funcionamento.
- **🔌 Integração Omnichannel (WhatsApp)**: Suporte pronto para a API Oficial de WhatsApp (Twilio) e Evolution API, garantindo gestão centralizada do webhook e disparo nativo de *interactive buttons*.
- **⚡ Cache & Alta Concorrência**: Stack assíncrono sobre o FastAPI com Redis (sessões de usuários e limite de chamadas LLM) e MongoDB, assegurando baixíssima latência na resposta de dezenas de clientes ao mesmo tempo.
- **🔒 Segurança e Resiliência**: Controle de falhas em cadeia, retries automáticos no provedor de inferência, e `fallback_responses` bem definidos para sempre manter a integridade da interação.
- **👁️ Visão Computacional (Visão)**: Integrações desenhadas para utilizar modelos Vision na interpretação de áudios/imagens mandados via WhatsApp, estendendo a capacidade de atendimento.

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologia | Propósito no Projeto |
| :--- | :--- | :--- |
| **Backend** | `FastAPI (Python)` | API assíncrona de alta performance para lidar com os webhooks do WA. |
| **Inference/AI** | `Groq (Llama 3)` | Geração de respostas instantâneas e extração estruturada de contexto (Tool Calling). |
| **Banco de Dados** | `MongoDB (Motor)` | Documentos flexíveis para os Agentes, cardápios e histórico massivo de chat. |
| **Cache & Sessão** | `Redis` | Respeito de state machine dos fluxos conversacionais e rate limiting rápido. |
| **Mensageria** | `Twilio / Evolution API` | Gateways para recepção e envio dos fluxos no Whatsapp. |

---

## 📐 Arquitetura do Sistema

O coração do sistema está no módulo **`core/universal_engine.py`** e **`core/orchestrator_vX.py`**.

1. **Roteamento de Webhook:** A mensagem entra pelo FastAPI, passa por identificação do número comercial e busca o "Agente" associado no MongoDB.
2. **Contextualização & Estado:** O Redis rapidamente traz a "Sessão" deste usuário (ex: no meio de pedir o Endereço).
3. **Decisão Inteligente LLM:** 
   * *O Usuário preencheu os requisitos do Estado atual?* (LLM verifica os dados via RAG/Menu Validation).
   * *O Usuário tentou mudar de assunto (Intent Switching)?* (LLM corrige a rota e adota uma intent global).
4. **Tool Calling & Validação:** Se validado (ex: o usuário pediu um lanche real do Menu), roda validadores Python e confirma no cache.
5. **Geração da Resposta:** O chatbot responde humanizadamente e atualiza a máquina de estados, disparando para o WhatsApp sender.

---

## 💡 Valor Analítico e Comercial

Muitos chatbots baseiam-se em árvores de decisão antigas ou apenas jogam um prompt grande na IA e "rezam" para dar certo. 
A arquitetura deste sistema foi desenhada para resolver um problema real e contínuo de negócios B2C e B2B: **A previsibilidade no lucro**. 

Através do acoplamento do sistema lógico rígido com a naturalidade de IA, o software é perfeitamente "vencível" num modelo de assinaturas (SaaS), limitando alucinações de LLM enquanto resolve 80%+ das dores de clientes instantaneamente através da IA.

---

>
