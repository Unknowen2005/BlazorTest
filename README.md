# 🚀 Guia de Hospedagem & Implantação de Aplicações Blazor (.NET)

> **Documento de Pesquisa & Desenvolvimento (P&D)**  
> **Solicitante:** Constantino J. Soyto (Departamento de Design)  
> **Data:** 27 de Julho de 2026  
> **Objetivo:** Estabelecer a estratégia técnica, arquitetural e os procedimentos operacionais para hospedagem e publicação de ambientes de homologação/testes de aplicações desenvolvidas em Blazor (.NET).

---

## 📋 Sumário
- [1. Visão Geral](#1-visão-geral)
- [2. Comparativo de Arquiteturas Blazor](#2-comparativo-de-arquiteturas-blazor)
- [3. Matriz de Provedores de Hospedagem](#3-matriz-de-provedores-de-hospedagem)
- [4. Criação de Aplicação Mínima de Teste](#4-criação-de-aplicação-mínima-de-teste)
- [5. Compilação e Publicação (Publish)](#5-compilação-e-publicação-publish)
- [6. Guia Passo a Passo: Implantação no MonsterASP.NET](#6-guia-passo-a-passo-implantação-no-monsteraspnet)
- [7. Resolução de Problemas (Troubleshooting)](#7-resolução-de-problemas-troubleshooting)

---

## 1. Visão Geral
Este repositório consolida o estudo de viabilidade técnica para a hospedagem rápida, eficiente e de baixo custo de aplicações **Blazor (.NET)**. O foco principal destas diretrizes é prover um ecossistema ágil para **ambientes de teste, homologação e prototipagem**, garantindo o cumprimento de prazos sem comprometer a estabilidade do serviço.

---

## 2. Comparativo de Arquiteturas Blazor

A escolha do provedor e da infraestrutura ideal depende do modelo de hospedagem do Blazor utilizado no projeto:

| Característica | Blazor Server / Web App (.NET 8/9) | Blazor WebAssembly (WASM) |
| :--- | :--- | :--- |
| **Execução** | No servidor (Server-Side) | No navegador do cliente (Client-Side) |
| **Comunicação** | WebSockets de alta frequência via SignalR | Requições HTTP / APIs REST estáticas |
| **Requisito de Servidor** | Requer Runtime do .NET e suporte a WebSockets | Apenas servidor de arquivos estáticos (CDN) |
| **Uso Recomendado** | Sistemas corporativos com regra de negócio pesada | Interfaces estáticas, landing pages e PWA |

---

## 3. Matriz de Provedores de Hospedagem

| Provedor | Modalidade | Arquitetura Indicada | Custo Estimado | Destaques |
| :--- | :--- | :--- | :--- | :--- |
| **MonsterASP.NET** | PaaS / Windows IIS | Blazor Server / Web App | Gratuito (Sandbox) / ~$1.95 | Suporte nativo a .NET e MSSQL; setup em minutos. |
| **Netlify / Vercel** | CDN Estática | Blazor WebAssembly (WASM) | Gratuito | Deploy ultra-rápido via upload de pasta estática ou Git. |
| **Azure App Service** | PaaS Nuvem | Blazor Server / Web App | Pago (Camada F1 grátis) | Solução empresarial oficial da Microsoft com escalabilidade. |
| **ngrok** | Tunneling | Ambas (Sessão ao vivo) | Gratuito | Expõe a porta local (`localhost`) para a web em tempo real. |

---

## 4. Criação de Aplicação Mínima de Teste

Para realizar a validação da infraestrutura de hospedagem, utilize a CLI do .NET para criar um projeto Blazor básico:

```bash
# 1. Criar um novo projeto Blazor
dotnet new blazor -o BlazorTesteApp

# 2. Navegar para a pasta do projeto
cd BlazorTesteApp

# 3. Executar localmente para validar
dotnet run
