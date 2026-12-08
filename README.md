# SISTOLDA — Sistema Integrado de Controle Operacional

Aplicação web desenvolvida para organizar e digitalizar processos administrativos e operacionais, substituindo controles manuais por fluxos centralizados, registros estruturados e histórico de movimentações.

> Projeto de portfólio para demonstrar análise de processos, desenvolvimento Full Stack, integração entre interface e API e persistência de dados.

## Problema e proposta

Processos controlados manualmente podem dificultar a consulta de informações, a padronização das rotinas e o acompanhamento das movimentações. O SISTOLDA propõe reunir esses controles em uma aplicação web com módulos específicos e uma interface única.

## Funcionalidades

- Controle de chaves, com registro de retirada, devolução e histórico.
- Gerenciamento de viaturas.
- Registro e acompanhamento de visitantes.
- Controle de materiais.
- Gerenciamento de usuários e permissões.
- Histórico de movimentações e registros de auditoria.
- Painel de acompanhamento operacional.
- Fluxos de autenticação e confirmação de operações.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Front-end | React, TypeScript, Vite |
| Interface | Tailwind CSS, componentes Radix UI |
| Estado e dados | TanStack Query |
| Back-end | Node.js, Express |
| Banco de dados | SQLite com better-sqlite3 |
| Autenticação | JWT e bcryptjs |
| Ferramentas | Git, GitHub, npm |

## Arquitetura resumida

```text
Interface web (React + TypeScript)
              |
              v
        API HTTP (Express)
              |
              v
       Regras de negócio
              |
              v
        Banco SQLite
```

A separação entre interface, API e persistência facilita a manutenção e permite evoluir os módulos de forma organizada.

## Competências demonstradas

- Construção de interfaces com React e TypeScript.
- Integração entre front-end e back-end.
- Criação e consumo de endpoints HTTP.
- Modelagem e persistência de dados relacionais.
- Implementação de autenticação e controle de permissões.
- Organização de regras de negócio e fluxos operacionais.
- Desenvolvimento orientado a necessidades reais.

## Segurança e privacidade

Este repositório deve conter apenas código e documentação apropriados para divulgação pública. Não publique credenciais, tokens, arquivos `.env`, bancos de dados reais, registros operacionais, dados pessoais, identificadores individuais ou configurações internas.

Para demonstrações, utilize exclusivamente dados fictícios e ambientes isolados.

## Evolução

O projeto pode evoluir com melhorias de cobertura de testes, documentação da API, validação de entradas, observabilidade, relatórios e aprimoramentos de acessibilidade e experiência do usuário.

## Autor

**Italo Matheus**  
Desenvolvimento de Software · Análise e Desenvolvimento de Sistemas (em andamento)

[GitHub](https://github.com/italomatheus355)
