# Fina Stampa — Portfólio público

> Solução de gestão para acompanhar vendas, encomendas, produtos, despesas e relatórios, combinando aplicativo Android e uma central de apoio no computador.

**Status:** Solução privada em manutenção e evolução.

**[Abrir apresentação visual](./index.html)** · **[GitHub do desenvolvedor](https://github.com/luka8013)**

## Sobre o projeto

Desenvolvimento de um sistema de gestão comercial com experiência Android e uma central desktop para apoiar processos administrativos e operacionais.

## Problema

Pedidos, produtos, movimentações e relatórios podem se fragmentar quando a operação depende de registros manuais em vários lugares.

## Solução

Organizar as etapas da rotina comercial em fluxos de cadastro, acompanhamento e consulta, com papéis de acesso e infraestrutura de dados integrada.

## Funcionalidades

- **Vendas e encomendas:** Fluxos de registro e acompanhamento de pedidos e seus estados.
- **Produtos e estoque:** Organização das informações de produtos e do acompanhamento operacional.
- **Despesas e caixa:** Controle de movimentações e visão administrativa das operações.
- **Relatórios:** Consulta de registros e indicadores para apoiar o acompanhamento da atividade.
- **Acesso por papéis:** Perfis como administração e vendas, com regras de permissão no serviço de dados.
- **Atualizações e notificações:** Fluxos para avisos e distribuição controlada de versões do aplicativo.

## Tecnologias e arquitetura

React Native, Expo SDK 54, TypeScript, Firebase Auth, Firestore, Cloudinary.

- **Aplicativo:** React Native, Expo Router e TypeScript.
- **Identidade e dados:** Firebase Authentication, Firestore e regras de acesso.
- **Arquivos e mídia:** Integração com serviços de imagens e suporte a documentos.
- **Entrega:** Testes e automações de build, com distribuição de APK controlada.

## Aprendizados técnicos

- Construção de fluxos de venda com estados de pedidos
- Permissões vinculadas à identidade e às regras do banco
- Cuidados com assinatura, distribuição e atualização de aplicativos Android

## Privacidade e acesso ao código

O código-fonte original está em um **repositório privado**. Este repositório público publica somente a apresentação do projeto; não contém código de produção, dados de usuários ou clientes, chaves, configurações de banco ou APKs.

A prévia de interface na página é **ilustrativa**, e não uma captura real. A migração para autenticação Supabase é planejada, não uma funcionalidade implantada nesta descrição.

## Autor

[GitHub: @luka8013](https://github.com/luka8013)
