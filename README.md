# FFive Hub & FFive Intelligence

<p align="left">
  <a href="https://ffive-hub.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/Site%20Oficial-ffive--hub.vercel.app-ea580c?style=for-the-badge&logo=vercel&logoColor=white" alt="Site Oficial FFive Hub" />
  </a>
  <a href="https://ffive-hub-app.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/Plataforma%20Webapp-ffive--hub--app.vercel.app-18181b?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Webapp FFive Hub" />
  </a>
</p>

**Workspace corporativo unificado modular por profissão** — construído para equipes que projetam, administram, auditam, analisam, filtram e documentam sem depender de ferramentas desconectadas.

> **Sua empresa ainda usa Excel? Isso ficou no passado.**
> Por aqui, traduzimos planilhas pesadas de obra, orçamento SINAPI/BDI, safra, PCP/PCM ou controladoria em uma **solução personalizada e interativa**, gerando painéis executivos, filtros cruzados em tempo real, trilhas de auditoria e exportação limpa em CSV e JSON em um clique.

## 12 Profissões Modulares por `#tags`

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
| **Jurídico & Legal Ops (`juridico-open`)** | Adaptação exclusiva de [`criptogus/juridico-open`](https://github.com/criptogus/juridico-open) (MIT · `ctresb/leis`): pesquisa legislativa com `path`/`commit`/`SHA-256`, 9 skills jurídicas, LGPD, Licitações 14.133, contratos, prazos e conector MCP read-only |
| **Documentação & Filtros** | Busca instantânea, Filtros Combinados Multi-Área, Pareceres Versionados e Export CSV/JSON |
| **Gestão Corporativa & PMO** | Portfólio, Equipes, FFive Intelligence (IA contextual), CRM FFive Flux e Painel Super-Admin |

## Segurança

O código-fonte da aplicação web e do backend de autenticação é mantido em repositório privado dedicado (**`zackdartdev/ffive-hub-src`**), com verificação server-side via `scrypt` + `timingSafeEqual`, emissão CSPRNG de 60 bits, cookie `HttpOnly` e cofre persistente criptografado em **AES-256-GCM**.
