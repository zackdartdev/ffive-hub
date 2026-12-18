# FFive Hub

[Open the workspace](https://ffive-hub-app.vercel.app/) · [Product overview](https://ffive-hub.vercel.app/)

A service order, a construction milestone and a financial entry can all refer to the same project. Each team needs a different view. FFive Hub organizes those views into twelve modules and checks access on the server.

## Repository scope

[index.html](index.html) redirects visitors to the hosted application. The Next.js source and authentication services are private. Inspect the destination locally without signing in.

```sh
# All three paths should point to the same application
git grep -o -E 'https://[^"]+' -- index.html
```

When changing the URL, check the HTML refresh, the call to `location.replace` and the fallback link. Test with JavaScript disabled to cover the alternate path.

## Access and integrations

The application distinguishes an invalid session (401) from a user lacking the required role (403). The server uses scrypt for credentials, HMAC-SHA256 for session signatures and AES-256-GCM for the data vault.

## Modules

| Area | Workflow |
| --- | --- |
| Civil engineering | Track construction phases in lists, Kanban and Gantt views. Record site logs, inspections, outstanding work and ART documents. |
| Architecture | Manage DWG and IFC plans, revisions, finishes, the client portal and RRT documents. |
| Cost estimation | Compare SINAPI and TCPO costs, simulate BDI, run ABC analysis and track work against spending. |
| Agriculture | Track farms, plots, yield, cost per hectare, soil moisture and CAR records. |
| ERP integration | Monitor SAP OData and BAPI activity for FI, CO, MM, PP, PM and SD. Explore ERPNext, n8n, BI and MCP connectors. |
| Production planning | Compare planned and actual production, monitor OEE and flag material shortages. |
| Maintenance | Track service orders, runtime hours, preventive maintenance, MTBF, MTTR and asset criticality. |
| Finance | Review cash flow over a 90-day horizon and compare budgeted, committed, actual and forecast costs by cost center. |
| Audit | Trace evidence across projects, tax records, SAP transactions and data protection reviews. |
| Legal operations | Search Brazilian legislation with FFive Lex, inspect source provenance and manage contracts and deadlines. The MCP search connector is read-only. |
| Documentation | Filter by area, status and source. Version documents and export CSV or JSON. |
| Project management | Review the portfolio, allocate teams and manage access through the admin panel. |
