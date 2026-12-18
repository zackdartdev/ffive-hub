# FFive Hub

[Entrar na plataforma](https://ffive-hub-app.vercel.app/) · [Conhecer o produto](https://ffive-hub.vercel.app/)

Uma ordem de serviço, uma medição de obra e um lançamento financeiro podem se referir ao mesmo projeto. Cada equipe precisa enxergar uma parte diferente desse trabalho. O FFive Hub organiza essas visões em 12 áreas e verifica o acesso no servidor.

## O que há neste repositório

O [index.html](index.html) encaminha o navegador para a aplicação hospedada. O código Next.js e os serviços de autenticação são privados. Para conferir o destino sem fazer login, use o Git dentro desta pasta.

```sh
# As duas formas de navegação devem apontar para a mesma aplicação
git grep -o -E 'https://[^"]+' -- index.html
```

Ao alterar o endereço, confira o refresh do HTML, a chamada a `location.replace` e o link de contingência. Um teste com JavaScript desativado cobre o caminho que costuma passar despercebido.

## Acesso e integrações

A aplicação distingue sessão inválida (401) de perfil sem permissão (403). O servidor valida credenciais com scrypt e assina a sessão com HMAC-SHA256. O cofre de dados usa AES-256-GCM.

O painel SAP acompanha integrações OData/BAPI. No FFive Lex, a ferramenta MCP de pesquisa jurídica tem acesso somente para leitura.

## Áreas de trabalho

| Vertical | Principais Recursos |
| :--- | :--- |
| **Engenharia Civil** | Obras em 7–8 fases (Lista, Kanban, Gantt), Diário de Obra, Vistorias, Pendências e ART CREA |
| **Arquitetura & Urbanismo** | Central de Plantas BIM/CAD (DWG/IFC), Compatibilização, Portal do Cliente e RRT CAU |
| **Orçamento de Obras & Custos** | Composições SINAPI/TCPO, Simulador de BDI, Curva ABC e Medições Físico-Financeiras |
| **Agronegócio & Fazendas** | Gestão Multi-Fazenda, Talhões, Safra (`sc/ha`), Custo/ha, Umidade do Solo, Silos e CAR |
| **SAP & Integrações ERP** | Gateway OData/BAPI (`FI`, `CO`, `MM`, `PP`, `PM`, `SD`) + Conectores Open-Source (ERPNext, n8n, BI, MCP) |
| **PCP · Produção** | Ordens de Produção (`OPs`), OEE global, Planejado vs Realizado e Gargalos de Linha |
| **PCM · Manutenção** | Ordens de Serviço (`OS`), Controle de Horímetros, Preventivas, MTBF, MTTR e Criticidade ABC |
| **Controladoria & Financeiro** | Fluxo de Caixa ±90 dias, Lançamentos, Extrato e DRE por Centro de Custo (Capex/Opex/EAC) |
| **Auditoria & Compliance** | Trilhas de Evidências (NBR 6118, RDC-50, CAR, SAP MM/CO, LGPD, BDI e Fiscal) |
| **Jurídico & Legal Ops (`FFive Lex`)** | Motor proprietário **FFive Lex** isolado no servidor: pesquisa legislativa com `path`/`commit`/`SHA-256`, 9 skills jurídicas, LGPD, Licitações 14.133, contratos, prazos e conector MCP read-only |
| **Documentação & Filtros** | Busca instantânea, Filtros Combinados Multi-Área, Pareceres Versionados e Export CSV/JSON |
| **Gestão Corporativa & PMO** | Portfólio, Equipes, FFive Intelligence (IA contextual), CRM FFive Flux e Painel Super-Admin |
