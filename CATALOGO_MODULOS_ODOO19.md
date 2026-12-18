# Catálogo de Módulos — Odoo Community 19.0

Catálogo gerado automaticamente a partir da instalação limpa do **Odoo Community 19.0** no banco de dados **`teste`** e dos módulos instalados em [`addons/`](./addons).

## Resumo do Ambiente

| Item | Valor |
| --- | --- |
| **Versão do Odoo** | `19.0` (Community — imagem customizada `odoocommunity-odoo:19.0`) |
| **Banco de dados** | `teste` (PostgreSQL 16, idioma `pt_BR`, sem dados demo) |
| **URL Web** | `http://localhost:8069` |
| **Endpoint MuK MCP (IA)** | `http://localhost:8069/mcp` (Streamable HTTP: `POST` / `GET` / `DELETE`) |
| **Credenciais iniciais** | Usuário: `admin` / Senha: `admin` (Master Password: `admin`) |
| **Total de módulos instalados** | **323** |
| — Aplicativos principais (Menu de Apps) | **21** |
| — Módulos extras (`addons/` — OCA + MuK IT + MuK MCP) | **193** |
| — Módulos nativos do Odoo 19.0 | **130** |

---

## 1. Destaque: MuK MCP Server (Integração com Agentes de IA)

Os módulos da suíte **MuK MCP** foram localizados no repositório oficial `muk-it/odoo-modules` (branch `19.0`) e já estão instalados e ativos no banco `teste`:

- **`muk_mcp` (`19.0.3.3.4`) — MuK MCP Server**: expõe um servidor nativo do **Model Context Protocol (MCP)** diretamente no Odoo em `/mcp` (Streamable HTTP). Suporta geração de **MCP API Keys** por usuário com escopo e *rate limiting*, log de auditoria das chamadas, playground interativo no backend, prompts, ferramentas configuráveis, sandbox de execução e transferência de arquivos/anexos.
- **`muk_mcp_access` (`19.0.1.2.1`) — MuK MCP Access**: camada de defesa em profundidade (*whitelist* de modelos). Permite ao administrador definir exatamente quais modelos do Odoo podem ser descobertos ou consultados via MCP e se o acesso é somente leitura ou completo, independentemente das permissões normais do usuário.
- **`muk_mcp_skills` (`19.0.1.0.2`) — MuK MCP Skills**: implementa a extensão de **Skills** do protocolo MCP. Permite cadastrar instruções e arquivos de referência diretamente no Odoo para que clientes MCP compatíveis (Claude Desktop, Claude Code, Cursor, Windsurf, Codex CLI, etc.) descubram e carreguem habilidades sob demanda.

### Como conectar um cliente MCP ao Odoo 19

1. Acesse o Odoo em `http://localhost:8069` como administrador.
2. Vá em **Configurações → MuK MCP** (ou no perfil do usuário) e gere uma **MCP API Key**.
3. Opcionalmente, configure a *whitelist* de modelos em **MuK MCP → Access** e cadastre skills em **MuK MCP → Skills**.
4. Aponte seu cliente MCP (Streamable HTTP) para `http://localhost:8069/mcp` informando a chave gerada (o próprio menu **Connect** do módulo exibe o snippet pronto de configuração).

---

## 2. Aplicativos Principais (Menu de Apps)

| Módulo técnico | Nome | Origem | Versão |
| --- | --- | --- | --- |
| `account` | Faturamento | Odoo S.A. (Nativo) | `19.0.1.5` |
| `account_financial_report` | Account Financial Reports | OCA/account-financial-reporting | `19.0.0.0.27` |
| `auditlog` | Audit Log | OCA/server-tools | `19.0.2.0.2` |
| `calendar` | Calendário | Odoo S.A. (Nativo) | `19.0.1.1` |
| `contacts` | Contatos | Odoo S.A. (Nativo) | `19.0.1.0` |
| `crm` | CRM | Odoo S.A. (Nativo) | `19.0.1.9` |
| `helpdesk_mgmt` | Helpdesk Management | OCA/helpdesk | `19.0.1.5.2` |
| `hr` | Funcionários | Odoo S.A. (Nativo) | `19.0.1.1` |
| `hr_attendance` | Controle de Presença | Odoo S.A. (Nativo) | `19.0.2.0` |
| `hr_expense` | Despesas | Odoo S.A. (Nativo) | `19.0.2.1` |
| `hr_holidays` | Folgas | Odoo S.A. (Nativo) | `19.0.1.6` |
| `hr_skills` | Gestão de habilidades | Odoo S.A. (Nativo) | `19.0.1.0` |
| `l10n_br_fiscal` | Módulo fiscal brasileiro | OCA/l10n-brazil | `19.0.3.1.0` |
| `mail` | Mensagens | Odoo S.A. (Nativo) | `19.0.1.19` |
| `payroll` | Payroll | OCA/payroll | `19.0.1.0.2` |
| `project` | Projetos | Odoo S.A. (Nativo) | `19.0.1.4` |
| `project_todo` | Lista de Tarefas | Odoo S.A. (Nativo) | `19.0.1.0` |
| `purchase` | Compras | Odoo S.A. (Nativo) | `19.0.1.2` |
| `purchase_request` | Purchase Request | OCA/purchase-workflow | `19.0.1.0.4` |
| `sale_management` | Vendas | Odoo S.A. (Nativo) | `19.0.1.0` |
| `stock` | Inventário | Odoo S.A. (Nativo) | `19.0.1.1` |

---

## 3. Catálogo de Módulos Extras Instalados (`addons/`)

### 3.1 MuK MCP — Servidor MCP para Agentes de IA (3 módulos) (3 módulos)

**Repositórios (`19.0`):** `muk-it/odoo-modules`

Implementa um servidor **Model Context Protocol (MCP)** nativo dentro do Odoo 19 via **Streamable HTTP** (`POST/GET/DELETE /mcp`), permitindo conectar clientes de IA compatíveis (Claude Desktop, Claude Code, Cursor, Windsurf, Codex CLI, etc.) diretamente aos dados e operações do ERP com chaves de API MCP, controle granular de acesso por modelo (`muk_mcp_access`), auditoria, rate limit, playground interativo e extensão de Skills MCP (`muk_mcp_skills`).

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `muk_mcp` | MuK MCP Server | `muk-it/odoo-modules` | `19.0.3.3.4` | Model Context Protocol server for AI agent integration |
| `muk_mcp_access` | MuK MCP Access | `muk-it/odoo-modules` | `19.0.1.2.1` | Model-level access control for the MCP server |
| `muk_mcp_skills` | MuK MCP Skills | `muk-it/odoo-modules` | `19.0.1.0.2` | Serve skills written in Odoo to Claude and other MCP clients |

### 3.2 MuK IT — Tema Backend e Interface (10 módulos) (10 módulos)

**Repositórios (`19.0`):** `muk-it/odoo-modules`

Tema moderno responsivo para o backend do Odoo Community 19, com barra lateral fixa de apps, personalização de cores/modo escuro, chatter lateral, diálogos maximizáveis, persistência de largura de colunas e auto-refresh.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `muk_web_theme` | MuK Backend Theme | `muk-it/odoo-modules` | `19.0.1.4.9` | Odoo Community Backend Theme |
| `muk_web_appsbar` | MuK AppsBar | `muk-it/odoo-modules` | `19.0.1.1.14` | Adds a sidebar to the main screen |
| `muk_web_chatter` | MuK Chatter | `muk-it/odoo-modules` | `19.0.1.4.13` | Adds options for the chatter |
| `muk_web_colors` | MuK Colors | `muk-it/odoo-modules` | `19.0.1.0.9` | Customize your Odoo colors |
| `muk_web_dialog` | MuK Dialog | `muk-it/odoo-modules` | `19.0.1.0.12` | Adds options for the dialogs |
| `muk_web_group` | MuK Groups | `muk-it/odoo-modules` | `19.0.1.0.8` | Adds expand/collapse for views |
| `muk_web_list_column` | MuK List Columns | `muk-it/odoo-modules` | `19.0.1.0.8` | Save the list column width |
| `muk_web_list_mode` | MuK List Mode | `muk-it/odoo-modules` | `19.0.1.0.11` | Switch the mode of your list views |
| `muk_web_refresh` | MuK Web Refresh | `muk-it/odoo-modules` | `19.0.1.1.14` | Refresh views manually, automatically, or from the backend |
| `muk_web_utils` | MuK Web Utils | `muk-it/odoo-modules` | `19.0.1.2.8` | Adds utility features for the web client |

### 3.3 OCA — Folha de Pagamento e RH (11 módulos)

**Repositórios (`19.0`):** `OCA/payroll, OCA/hr, OCA/hr-attendance, OCA/hr-holidays, OCA/hr-expense`

Gestão completa de folha de pagamento e integração contábil, documentos de colaboradores, cursos/treinamentos, exames médicos, feriados públicos, justificativas de ponto e relatórios de despesas.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `payroll` | Payroll | `OCA/payroll` | `19.0.1.0.2` | Manage your employee payroll records |
| `payroll_account` | Payroll Accounting | `OCA/payroll` | `19.0.1.0.0` | Manage your payroll to accounting |
| `hr_employee_document` | HR Employee Document | `OCA/hr` | `19.0.1.0.1` | Documents attached to the employee profile |
| `hr_department_code` | HR department code | `OCA/hr` | `19.0.1.0.0` | HR department code |
| `hr_employee_age` | Employee Age | `OCA/hr` | `19.0.1.0.0` | Age field for employee |
| `hr_course` | HR Course | `OCA/hr` | `19.0.1.0.2` | This module allows your to manage employee's training courses |
| `hr_employee_medical_examination` | Employee Medical Examination | `OCA/hr` | `19.0.1.0.2` | Adds information about employee's medical examinations |
| `hr_job_category` | HR Job Employee Categories | `OCA/hr` | `19.0.1.0.0` | Adds tags to employee through contract and job position |
| `hr_attendance_reason` | HR Attendance Reason | `OCA/hr-attendance` | `19.0.1.0.0` | HR Attendance Reason |
| `hr_holidays_public` | HR Holidays Public | `OCA/hr-holidays` | `19.0.1.0.5` | Manage Public Holidays |
| `hr_expense_sheet` | Hr expense sheet | `OCA/hr-expense` | `19.0.1.0.4` | Hr expense sheet |

### 3.4 OCA — Contabilidade e Bancos (25 módulos)

**Repositórios (`19.0`):** `OCA/account-financial-reporting, OCA/account-financial-tools, OCA/account-reconcile, OCA/bank-statement-import, OCA/bank-payment, OCA/account-closing`

Suíte contábil e bancária da OCA: relatórios financeiros avançados (Razão, Balancete, Contas em Aberto), ativos imobilizados, exercícios e fechamento fiscal, reconciliação bancária OCA, importação de extratos (OFX, CAMT, QIF, CSV, XLSX) e ordens/modos de pagamento.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `account_financial_report` | Account Financial Reports | `OCA/account-financial-reporting` | `19.0.0.0.27` | OCA Financial Reports |
| `account_tax_balance` | Tax Balance | `OCA/account-financial-reporting` | `19.0.1.0.3` | Compute tax balances based on date range |
| `partner_statement` | Partner Statement | `OCA/account-financial-reporting` | `19.0.1.1.1` | OCA Financial Reports |
| `account_usability` | Account - Missing Menus & Saxon Accounting | `OCA/account-financial-tools` | `19.0.1.1.0` | Adds missing menu entries for Account module and adds the option to enable Saxon Accounting |
| `account_fiscal_year` | Account Fiscal Year | `OCA/account-financial-tools` | `19.0.1.0.1` | Create Account Fiscal Year |
| `account_fiscal_year_closing` | Fiscal year closing | `OCA/account-closing` | `19.0.1.0.2` | Generic fiscal year closing wizard |
| `account_asset_management` | Assets Management | `OCA/account-financial-tools` | `19.0.1.0.5` | Assets Management |
| `account_lock_date_update` | Account Lock Date Update | `OCA/account-financial-tools` | `19.0.1.0.0` | Allow an Account adviser to update locking date without having         access to all technical settings |
| `account_move_template` | Account Move Template | `OCA/account-financial-tools` | `19.0.1.0.1` | Templates for recurring Journal Entries |
| `account_move_print` | Account Move Print | `OCA/account-financial-tools` | `19.0.1.0.0` | Adds the option to print Journal Entries |
| `account_chart_update` | Detect changes and update the Account Chart from a template | `OCA/account-financial-tools` | `19.0.1.2.2` | Wizard to update a company's account chart from a template |
| `account_reconcile_oca` | Account Reconcile Oca | `OCA/account-reconcile` | `19.0.1.2.3` | Reconcile addons for Odoo CE accounting |
| `account_statement_base` | Bank Statement Base | `OCA/account-reconcile` | `19.0.1.0.1` | Base module for Bank Statements |
| `account_statement_import_base` | Base module for Bank Statement Import | `OCA/bank-statement-import` | `19.0.1.1.0` | Base module for Bank Statement Import |
| `account_statement_import_file` | Import Statement Files | `OCA/bank-statement-import` | `19.0.1.0.1` | Import Statement Files |
| `account_statement_import_file_reconcile_oca` | Import Statement Files and Go Direct to Reconciliation | `OCA/bank-statement-import` | `19.0.1.1.0` | Import Statement Files and Go Direct to Reconciliation |
| `account_statement_import_ofx` | Import OFX Bank Statement | `OCA/bank-statement-import` | `19.0.1.0.0` | Import OFX Bank Statement |
| `account_statement_import_camt` | CAMT Format Bank Statements Import | `OCA/bank-statement-import` | `19.0.1.0.0` | CAMT Format Bank Statements Import |
| `account_statement_import_qif` | Import QIF Bank Statements | `OCA/bank-statement-import` | `19.0.1.0.0` | Import QIF Bank Statements |
| `account_statement_import_sheet_file` | Bank Statement TXT/CSV Import (Base) | `OCA/bank-statement-import` | `19.0.2.0.6` | Import TXT/CSV files as Bank Statements in Odoo |
| `account_statement_import_sheet_file_xlsx` | Bank Statement XLSX Import | `OCA/bank-statement-import` | `19.0.2.0.0` | Import XLSX files as Bank Statements in Odoo |
| `account_payment_mode` | Account Payment Mode | `OCA/bank-payment` | `19.0.1.1.0` | Adds payment mode on partners and invoices |
| `account_payment_order` | Account Payment Order | `OCA/bank-payment` | `19.0.1.0.9` | Account Payment Order |
| `account_payment_purchase` | Account Payment Purchase | `OCA/bank-payment` | `19.0.1.0.0` | Adds Bank Account and Payment Mode on Purchase Orders |
| `account_payment_sale` | Account Payment Sale | `OCA/bank-payment` | `19.0.1.0.1` | Adds payment mode on sale orders |

### 3.5 OCA — Localização Brasil (26 módulos)

**Repositórios (`19.0`):** `OCA/l10n-brazil`

Localização fiscal, contábil e cadastral brasileira completa (OCA/l10n-brazil): CPF/CNPJ/IE, consulta automática de CEP e CNPJ, planos de contas (Simples Nacional e Regime Normal), motor fiscal, certificado A1, NF-e, NFS-e / NFS-e Nacional, vendas, compras, estoque, RH e cotações BCB.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `l10n_br_base` | Brazilian Localization Base | `OCA/l10n-brazil` | `19.0.3.1.0` | Customization of base module for implementations in Brazil. |
| `l10n_br_zip` | Brazilian Localisation ZIP Codes | `OCA/l10n-brazil` | `19.0.2.0.0` | Brazilian Localisation ZIP Codes |
| `l10n_br_cnpj_search` | Brazilian Localization CNPJ Search | `OCA/l10n-brazil` | `19.0.1.3.0` | Integração com os Webservices da ReceitaWS, SerPro e cpfcnpj.com.br |
| `l10n_br_crm` | Brazilian Localization CRM | `OCA/l10n-brazil` | `19.0.3.0.0` | Brazilian Localization CRM |
| `l10n_br_crm_cnpj_search` | Brazilian Localization CRM CNPJ Search | `OCA/l10n-brazil` | `19.0.2.0.0` | CNPJ search in CRM Lead |
| `l10n_br_hr` | Brazilian Localization HR | `OCA/l10n-brazil` | `19.0.2.0.0` | Brazilian Localization HR |
| `l10n_br_fiscal` | Módulo fiscal brasileiro | `OCA/l10n-brazil` | `19.0.3.1.0` | Fiscal module/tax engine for Brazil |
| `l10n_br_fiscal_certificate` | A1 fiscal certificate management for Brazil | `OCA/l10n-brazil` | `19.0.2.0.0` | A1 fiscal certificate management for Brazil |
| `l10n_br_fiscal_edi` | Common EDI fiscal features | `OCA/l10n-brazil` | `19.0.2.1.0` | Common EDI fiscal features |
| `l10n_br_account` | Invoicing and accounting entries for Brazil | `OCA/l10n-brazil` | `19.0.2.1.0` | Invoicing and accounting entries for Brazil |
| `l10n_br_account_due_list` | Brazilian Account Due List | `OCA/l10n-brazil` | `19.0.1.0.1` | Brazilian Account Due List |
| `l10n_br_account_payment_order` | Brazilian Payment Order | `OCA/l10n-brazil` | `19.0.2.1.0` | Brazilian Payment Order |
| `l10n_br_coa` | Base dos Planos de Contas | `OCA/l10n-brazil` | `19.0.2.0.0` | Base do Planos de Contas brasileiros |
| `l10n_br_coa_simple` | Plano de Contas para Pequena Empresa (ITG 1000) | `OCA/l10n-brazil` | `19.0.2.0.0` | Plano de Contas ITG 1000 para Microempresas e Empresa de Pequeno Porte |
| `l10n_br_coa_generic` | Plano de Contas para empresas do Regime normal | `OCA/l10n-brazil` | `19.0.2.0.0` | Plano de Contas para empresas do Regime normal         (Micro e pequenas empresas) |
| `l10n_br_nfe` | NF-e | `OCA/l10n-brazil` | `19.0.2.1.0` | Eletronic Invoicing for Brazil / NF-e |
| `l10n_br_nfe_spec` | NF-e abstract models | `OCA/l10n-brazil` | `19.0.1.1.1` | NF-e abstract models generated by xsdata-odoo from the official xsd |
| `l10n_br_account_nfe` | Account NFe/NFC-e Integration | `OCA/l10n-brazil` | `19.0.1.1.0` | Integration between l10n_br_account and l10n_br_nfe |
| `l10n_br_nfse` | NFS-e | `OCA/l10n-brazil` | `19.0.2.1.0` | Root electronic invoice for service / NFS-e module |
| `l10n_br_nfse_spec` | NFS-e abstract models | `OCA/l10n-brazil` | `19.0.1.0.0` | NFS-e abstract models generated by xsdata-odoo from the official xsd |
| `l10n_br_nfse_nacional` | NFS-e Nacional | `OCA/l10n-brazil` | `19.0.2.1.0` | Brazilian Electronic Invoice for Services (National Standard) |
| `l10n_br_sale` | Brazilian Localization Sale | `OCA/l10n-brazil` | `19.0.2.1.0` | Brazilian Localization Sale |
| `l10n_br_purchase` | Brazilian Localization Purchase | `OCA/l10n-brazil` | `19.0.2.1.0` | Brazilian Localization Purchase |
| `l10n_br_stock` | Brazilian Localization Warehouse | `OCA/l10n-brazil` | `19.0.1.0.0` | Brazilian Localization Warehouse |
| `l10n_br_currency_rate_update` | Currency Rate Update BR | `OCA/l10n-brazil` | `19.0.2.0.0` | Update exchange rates using OCA modules for Brazil |
| `spec_driven_model` | Spec Driven Model | `OCA/l10n-brazil` | `19.0.2.1.0` | XML binding for Odoo: XML to Odoo models and models to XML. |

### 3.6 OCA — Vendas, Comissões e CRM (23 módulos)

**Repositórios (`19.0`):** `OCA/sale-workflow, OCA/commission, OCA/crm`

Aprovações e bloqueios de pedidos, revisões, exceções, fluxo automático de vendas, descontos globais, histórico de preços, motor completo de cálculo e liquidação de comissões, além de reclamações, ligações e conversão de leads em projetos/tarefas no CRM.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `sale_exception` | Sale Exception | `OCA/sale-workflow` | `19.0.1.0.2` | Custom exceptions on sale order |
| `sale_order_approval_block` | Sale Order Approval Block | `OCA/sale-workflow` | `19.0.1.0.0` | Block sale orders with approval reasons |
| `sale_cancel_reason` | Sale Cancel Reason | `OCA/sale-workflow` | `19.0.1.0.0` | Sale Cancel Reason |
| `sale_order_revision` | Sale order revisions | `OCA/sale-workflow` | `19.0.1.0.0` | Keep track of revised quotations |
| `sale_order_type` | Sale Order Type | `OCA/sale-workflow` | `19.0.1.6.2` | Sale Order Type |
| `sale_automatic_workflow` | Sale Automatic Workflow | `OCA/sale-workflow` | `19.0.1.2.1` | Sale Automatic Workflow |
| `sale_global_discount` | Sale Global Discount | `OCA/sale-workflow` | `19.0.1.0.1` | Sale Global Discount |
| `sale_advance_payment` | Sale Advance Payment | `OCA/sale-workflow` | `19.0.1.2.0` | Allow to add advance payments on sales and then use them on invoices |
| `sale_order_note_template` | Sale Orders Terms and conditions Templates | `OCA/sale-workflow` | `19.0.1.0.0` | Add sale orders terms and conditions template that can be used to quickly fullfill sale order terms and conditions |
| `sale_order_tag` | Sale Order Tags | `OCA/sale-workflow` | `19.0.1.0.0` | Adds Tags to Sales Orders. |
| `sale_order_line_price_history` | Sale order line price history | `OCA/sale-workflow` | `19.0.1.1.0` | Sale order line price history |
| `sale_last_price_info` | Product Last Price Info - Sale | `OCA/sale-workflow` | `19.0.1.0.0` | Product Last Price Info - Sale |
| `commission_oca` | Commissions OCA | `OCA/commission` | `19.0.2.1.2` | Commissions OCA |
| `sale_commission_oca` | Sales commissions OCA | `OCA/commission` | `19.0.1.0.1` | Sales commissions OCA |
| `account_commission_oca` | Account commissions OCA | `OCA/commission` | `19.0.1.0.2` | Account commissions OCA |
| `hr_commission_oca` | HR commissions OCA | `OCA/commission` | `19.0.1.0.0` | HR commissions OCA |
| `crm_claim` | Claims Management | `OCA/crm` | `19.0.1.0.1` | Track your customers/vendors claims and grievances. |
| `crm_lead_code` | Sequential Code for Leads / Opportunities | `OCA/crm` | `19.0.1.0.0` | Sequential Code for Leads / Opportunities |
| `crm_phonecall` | CRM Phone Calls | `OCA/crm` | `19.0.1.0.1` | CRM Phone Calls |
| `crm_industry` | CRM Industry | `OCA/crm` | `19.0.1.0.0` | Link leads/opportunities to industries |
| `crm_lost_reason_required` | CRM Lost Reason Required | `OCA/crm` | `19.0.1.0.0` | Make the lost reason mandatory when marking a lead/opportunity as lost |
| `crm_project_create` | CRM Project Create | `OCA/crm` | `19.0.1.0.0` | Allow create projects from lead/opportunity |
| `crm_lead_to_task` | Lead to Task | `OCA/crm` | `19.0.1.0.0` | Create Tasks from Leads/Opportunities |

### 3.7 OCA — Compras (10 módulos)

**Repositórios (`19.0`):** `OCA/purchase-workflow`

Requisições de compra internas (`purchase_request`), tipos e alçadas de aprovação, regras de exceção, numeração separada de cotações (RFQ), histórico do último preço, status de recebimento e adiantamentos a fornecedores.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `purchase_request` | Purchase Request | `OCA/purchase-workflow` | `19.0.1.0.4` | Use this module to have notification of requirements of materials and/or external services and keep track of such requirements. |
| `purchase_request_type` | Purchase Request Type | `OCA/purchase-workflow` | `19.0.1.0.0` | Purchase Request Type |
| `purchase_order_approved` | Purchase Order Approved | `OCA/purchase-workflow` | `19.0.1.0.2` | Add a new state 'Approved' in purchase orders. |
| `purchase_exception` | Purchase Exception | `OCA/purchase-workflow` | `19.0.1.0.0` | Custom exceptions on purchase order |
| `purchase_order_type` | Purchase Order Type | `OCA/purchase-workflow` | `19.0.3.0.0` | Purchase Order Type |
| `purchase_rfq_number` | Purchase For Quotation Numeration | `OCA/purchase-workflow` | `19.0.1.0.0` | Different sequence for purchase for quotations |
| `purchase_last_price_info` | Purchase Product Last Price Info | `OCA/purchase-workflow` | `19.0.1.0.0` | Purchase Product Last Price Info |
| `purchase_reception_status` | Purchase Reception Status | `OCA/purchase-workflow` | `19.0.1.0.0` | Add reception status on purchase orders (OCA logic) |
| `purchase_tag` | Purchase Tags | `OCA/purchase-workflow` | `19.0.1.1.0` | Allows to add multiple tags to purchase orders |
| `purchase_advance_payment` | Purchase Advance Payment | `OCA/purchase-workflow` | `19.0.1.0.2` | Allow to add advance payments on purchase orders |

### 3.8 OCA — Projetos e Horas (19 módulos)

**Repositórios (`19.0`):** `OCA/project, OCA/timesheet`

Templates de descrição e estágios padrão, hierarquia de projetos e tags, chaves e códigos sequenciais de tarefas, visão timeline/Gantt, folhas de ponto/horas (`hr_timesheet_sheet`) com aprovação e cronômetro iniciar/parar.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `project_key` | Project Key | `OCA/project` | `19.0.1.1.1` | Module decorates projects and tasks with Project Key |
| `project_type` | Project Types | `OCA/project` | `19.0.1.0.1` | Project Types |
| `project_timeline` | Project timeline | `OCA/project` | `19.0.1.0.1` | Timeline view for projects |
| `project_timeline_hr_timesheet` | Project Timeline - Timesheet | `OCA/project` | `19.0.1.0.0` | Shows the progress of tasks on the timeline view. |
| `project_task_code` | Sequential Code for Tasks | `OCA/project` | `19.0.1.1.1` | Sequential Code for Tasks |
| `project_task_description_template` | Project Task Description Template | `OCA/project` | `19.0.1.1.0` | Add a description template to project tasks |
| `project_task_default_stage` | Project Task Default Stage | `OCA/project` | `19.0.1.0.0` | Recovery default task stages for projects from v8 |
| `project_tag_hierarchy` | Project Tag Hierarchy | `OCA/project` | `19.0.1.0.0` | Project Tag Hierarchy |
| `project_parent` | Project Parent | `OCA/project` | `19.0.1.0.0` | Project Parent |
| `project_pivot` | Pivot view for projects | `OCA/project` | `19.0.1.0.0` | Pivot view for projects |
| `project_milestone_status` | Project Milestone Status | `OCA/project` | `19.0.1.0.0` | Project Milestone Status |
| `project_department` | Project Department Categorization | `OCA/project` | `19.0.1.0.0` | Project Department Categorization |
| `hr_timesheet_sheet` | HR Timesheet Sheet | `OCA/timesheet` | `19.0.1.0.2` | Timesheet Sheets, Activities |
| `hr_timesheet_time_control` | Project timesheet time control | `OCA/timesheet` | `19.0.1.0.5` | Project timesheet time control |
| `hr_timesheet_begin_end` | Timesheet - Begin/End Hours | `OCA/timesheet` | `19.0.1.0.0` | Timesheet - Begin/End Hours |
| `hr_timesheet_day_week` | Timesheets - Day of Week | `OCA/timesheet` | `19.0.1.0.0` | Timesheets - Day of Week |
| `hr_timesheet_task_required` | Hr Timesheet Task Required | `OCA/timesheet` | `19.0.1.0.0` | Set task on timesheet as a mandatory field |
| `hr_timesheet_task_domain` | Task Log: limit Task by Project | `OCA/timesheet` | `19.0.1.0.0` | Limit task selection to tasks on currently-selected project |
| `crm_timesheet` | CRM Timesheet | `OCA/timesheet` | `19.0.1.1.1` | CRM Timesheet |

### 3.9 OCA — Relatórios (9 módulos)

**Repositórios (`19.0`):** `OCA/reporting-engine`

Motor de exportação de relatórios em Excel (`.xlsx`), CSV e documentos ODT/DOCX (`report_py3o`), marca d'água e criptografia em PDFs QWeb, QR Codes, templates de comentários e editor BI SQL.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `report_xlsx` | Base report xlsx | `OCA/reporting-engine` | `19.0.1.0.4` | Base module to create xlsx report |
| `report_xlsx_helper` | Report xlsx helpers | `OCA/reporting-engine` | `19.0.1.0.0` | Report xlsx helpers |
| `report_csv` | Base report csv | `OCA/reporting-engine` | `19.0.1.0.1` | Base module to create csv report |
| `report_py3o` | Py3o Report Engine | `OCA/reporting-engine` | `19.0.1.0.1` | Reporting engine based on Libreoffice (ODT -> ODT, ODT -> PDF, ODT -> DOC, ODT -> DOCX, ODS -> ODS, etc.) |
| `report_qweb_pdf_watermark` | Pdf watermark | `OCA/reporting-engine` | `19.0.1.1.0` | Add watermarks to your QWEB PDF reports |
| `report_qweb_encrypt` | Report Qweb Encrypt | `OCA/reporting-engine` | `19.0.1.0.1` | Allow to encrypt qweb pdfs |
| `report_qr` | Web QR Manager | `OCA/reporting-engine` | `19.0.1.0.0` | Web QR Manager |
| `bi_sql_editor` | BI SQL Editor | `OCA/reporting-engine` | `19.0.2.0.2` | BI Views builder, based on Materialized or Normal SQL Views |
| `base_comment_template` | Base Comments Templates | `OCA/reporting-engine` | `19.0.0.0.3` | Add conditional mako template to any reporton models that inherits comment.template. |

### 3.10 OCA — Auditoria, Backup, Autenticação e UX (23 módulos)

**Repositórios (`19.0`):** `OCA/server-tools, OCA/server-auth, OCA/server-ux`

Trilha de auditoria (`auditlog`), backup automático (`auto_backup`), limpeza de banco (`database_cleanup`), SSO/OpenID Connect (`auth_oidc`), chaves de API (`auth_api_key`), política de senhas, timeout de sessão, períodos (`date_range`) e edição em massa.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `auditlog` | Audit Log | `OCA/server-tools` | `19.0.2.0.2` | Audit Log |
| `auto_backup` | Database Auto-Backup | `OCA/server-tools` | `19.0.1.0.1` | Backups database |
| `database_cleanup` | Database cleanup | `OCA/server-tools` | `19.0.1.0.8` | Database cleanup |
| `scheduler_error_mailer` | Scheduler Error Mailer | `OCA/server-tools` | `19.0.1.0.2` | Scheduler Error Mailer |
| `tracking_manager` | Tracking Manager | `OCA/server-tools` | `19.0.1.0.1` | This module tracks all fields of a model,                 including one2many and many2many ones. |
| `base_exception` | Exception Rule | `OCA/server-tools` | `19.0.1.0.1` | This module provide an abstract model to manage customizable     exceptions to be applied on different models (sale order, invoice, ...) |
| `base_technical_user` | Base Technical User | `OCA/server-tools` | `19.0.1.0.0` | Add a technical user parameter on the company |
| `auth_api_key` | Auth Api Key | `OCA/server-auth` | `19.0.1.1.1` | Authenticate http requests from an API key |
| `auth_oidc` | Authentication OpenID Connect | `OCA/server-auth` | `19.0.1.0.0` | Allow users to login through OpenID Connect Provider |
| `auth_session_timeout` | Inactive Sessions Timeout | `OCA/server-auth` | `19.0.1.0.0` | This module disable all inactive sessions since a given delay |
| `auth_user_case_insensitive` | Case Insensitive Logins | `OCA/server-auth` | `19.0.1.0.0` | Makes the user login field case insensitive |
| `password_security` | Password Security | `OCA/server-auth` | `19.0.1.0.3` | Allow admin to set password security requirements. |
| `user_log_view` | User's Log Viewer | `OCA/server-auth` | `19.0.1.0.0` | Allow to see user's actions log |
| `impersonate_login` | Impersonate Login | `OCA/server-auth` | `19.0.1.0.1` | tools |
| `date_range` | Date Range | `OCA/server-ux` | `19.0.1.0.4` | Manage all kind of date range |
| `date_range_account` | Date Range Account | `OCA/server-ux` | `19.0.1.0.0` | Add Date Range menu entry in Invoicing app |
| `base_cancel_confirm` | Base Cancel Confirm | `OCA/server-ux` | `19.0.1.0.2` | Base Cancel Confirm |
| `base_export_manager` | Manage model export profiles | `OCA/server-ux` | `19.0.1.0.1` | Manage model export profiles |
| `base_menu_visibility_restriction` | Base Menu Visibility Restriction | `OCA/server-ux` | `19.0.1.0.0` | Restrict (with groups) menu visibilty |
| `base_revision` | Base Revision (abstract) | `OCA/server-ux` | `19.0.1.0.0` | Keep track of revised document |
| `base_technical_features` | Technical features group | `OCA/server-ux` | `19.0.1.0.1` | Access to technical features without activating debug mode |
| `server_action_mass_edit` | Mass Editing | `OCA/server-ux` | `19.0.1.0.2` | Mass Editing |
| `developer_menu` | Developer Menu | `OCA/server-ux` | `19.0.1.0.0` | Shortcut menus for developer usage |

### 3.11 OCA — Integrações e Fila (9 módulos)

**Repositórios (`19.0`):** `OCA/queue, OCA/rest-framework, OCA/web-api, OCA/connector`

Fila assíncrona de jobs em PostgreSQL (`queue_job`), framework moderno de APIs REST com FastAPI (`fastapi`) e endpoints configuráveis com autenticação por API Key, além da arquitetura de conectores OCA.

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `queue_job` | Job Queue | `OCA/queue` | `19.0.2.7.0` | Job Queue |
| `queue_job_subscribe` | Queue Job Subscribe | `OCA/queue` | `19.0.1.0.0` | Control which users are subscribed to queue job notifications |
| `fastapi` | Odoo FastAPI | `OCA/rest-framework` | `19.0.1.3.1` | Odoo FastAPI endpoint |
| `endpoint` | Endpoint | `OCA/web-api` | `19.0.1.2.2` | Provide custom endpoint machinery. |
| `endpoint_auth_api_key` | Endpoint Auth API key | `OCA/web-api` | `19.0.1.0.0` | Provide API key auth for endpoints. |
| `endpoint_route_handler` | Endpoint route handler | `OCA/web-api` | `19.0.1.3.3` | Provide mixin and tool to generate custom endpoints on the fly. |
| `component` | Components | `OCA/connector` | `19.0.1.0.1` | Add capabilities to register and use decoupled components, as an alternative to model classes |
| `component_event` | Components Events | `OCA/connector` | `19.0.1.0.0` | Components Events |
| `connector` | Connector | `OCA/connector` | `19.0.1.0.0` | Connector |

### 3.12 OCA — Helpdesk (11 módulos)

**Repositórios (`19.0`):** `OCA/helpdesk`

Central completa de chamados (tickets, equipes, estágios Kanban, SLA, tipos, produtos, mesclagem, avaliações de satisfação e integração com Projetos, Timesheet, CRM e Vendas).

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `helpdesk_mgmt` | Helpdesk Management | `OCA/helpdesk` | `19.0.1.5.2` | Helpdesk |
| `helpdesk_mgmt_project` | Helpdesk Project | `OCA/helpdesk` | `19.0.1.0.0` | Add the option to select project in the tickets. |
| `helpdesk_mgmt_timesheet` | Helpdesk Ticket Timesheet | `OCA/helpdesk` | `19.0.1.0.0` | Add HR Timesheet to the tickets for Helpdesk Management. |
| `helpdesk_mgmt_crm` | Link between Helpdesk and CRM | `OCA/helpdesk` | `19.0.1.0.0` | Links helpdesk tickets with leads |
| `helpdesk_mgmt_sale` | Helpdesk Sale Order | `OCA/helpdesk` | `19.0.1.0.0` | Add the option to select project in the sale orders. |
| `helpdesk_mgmt_sla` | Helpdesk Ticket SLA | `OCA/helpdesk` | `19.0.1.1.0` | Add SLA to the tickets for Helpdesk Management. |
| `helpdesk_mgmt_rating` | Helpdesk Management Rating | `OCA/helpdesk` | `19.0.1.1.0` | This module allows customer to rate the assistance received         on a ticket. |
| `helpdesk_mgmt_merge` | Helpdesk Ticket Merge | `OCA/helpdesk` | `19.0.1.0.0` | Wizard to merge helpdesk tickets |
| `helpdesk_mgmt_activity` | Helpdesk Management Activity | `OCA/helpdesk` | `19.0.1.0.0` | Create Activities for Odoo records from the Helpdesk |
| `helpdesk_type` | Helpdesk Ticket Type | `OCA/helpdesk` | `19.0.1.1.0` | Add a type to your tickets |
| `helpdesk_product` | Helpdesk Product | `OCA/helpdesk` | `19.0.1.1.0` | Add the option to select product in the tickets. |

### 3.13 Dependências Técnicas OCA Instaladas Automaticamente (14 módulos)

Módulos de base e bibliotecas OCA instalados automaticamente para satisfazer dependências das suítes acima (ex.: CEP, parceiros, moedas, widgets, descontos, EDI, etc.).

| Módulo técnico | Nome | Repositório | Versão | Resumo |
| --- | --- | --- | --- | --- |
| `account_due_list` | Payments Due list | `OCA/account-payment` | `19.0.1.0.0` | List of open credits and debits, with due date |
| `account_global_discount` | Account Global Discount | `OCA/account-invoicing` | `19.0.1.0.1` | Account Global Discount |
| `auth_api_key_group` | Auth API key group | `OCA/server-auth` | `19.0.1.0.0` | Allow grouping API keys together.  Grouping per se does nothing. This feature is supposed to be used by other modules to limit access to services or records based on groups of keys. |
| `base_global_discount` | Base Global Discount | `OCA/server-backend` | `19.0.1.0.1` | Base Global Discount |
| `calendar_public_holiday` | Calendar Holidays Public | `OCA/calendar` | `19.0.1.0.1` | Manage Public Holidays |
| `currency_rate_update` | Currency Rate Update | `OCA/currency` | `19.0.1.0.1` | Update exchange rates using OCA modules |
| `hr_employee_relative` | HR Employee Relatives | `OCA/hr` | `19.0.1.0.0` | Allows storing information about employee's family |
| `mail_message_destiny_link_template` | Mail Message Destiny Link Template | `OCA/server-ux` | `19.0.1.0.0` | Mail template to show destiny records in chatter. |
| `partner_industry_secondary` | Partner Industry Secondary | `OCA/partner-contact` | `19.0.1.0.0` | Add secondary partner industries |
| `rpc_helper` | Disable RPC | `OCA/server-tools` | `19.0.1.0.0` | Helpers for disabling RPC calls |
| `sql_request_abstract` | SQL Request Abstract | `OCA/reporting-engine` | `19.0.1.0.1` | Abstract Model to manage SQL Requests |
| `uom_alias` | UOM Alias | `OCA/product-attribute` | `19.0.1.0.0` | Adds alias for UOM |
| `web_timeline` | Web timeline | `OCA/web` | `19.0.1.0.1` | Interactive visualization chart to show events in time |
| `web_widget_x2many_2d_matrix` | 2D matrix for x2many fields | `OCA/web` | `19.0.1.0.0` | Show list fields as a matrix |

---

## 4. Módulos Nativos do Odoo 19.0 Instalados (130 módulos)

Inclui os apps nativos solicitados (**Funcionários** `hr`, **Contatos** `contacts`, **CRM** `crm`) e os módulos nativos de suporte (Vendas, Compras, Projetos, Planilhas de Horas, Faturamento, Estoque, Discuss, OAuth, LDAP, Portal, etc.).

| Módulo técnico | Nome | Versão | App |
| --- | --- | --- | --- |
| `account` | Faturamento | `19.0.1.5` | Sim |
| `account_add_gln` | Adicionar parceiro GLN | `19.0.1.0` | Não |
| `account_edi_ubl_cii` | Importação/exportação de faturas eletrônicas com UBL/CII | `19.0.1.0` | Não |
| `account_payment` | Pagamento - Conta | `19.0.2.0` | Não |
| `account_qr_code_sepa` | Código QR SEPA da conta | `19.0.0.1` | Não |
| `analytic` | Contabilidade analítica | `19.0.1.2` | Não |
| `api_doc` | Documentação da API | `19.0.1.0` | Não |
| `attachment_indexation` | Lista de anexos e indexação de documentos | `19.0.2.1` | Não |
| `auth_ldap` | Autenticação via LDAP | `19.0.1.0` | Não |
| `auth_oauth` | Autenticação OAuth2 | `19.0.1.0` | Não |
| `auth_passkey` | Chaves de acesso | `19.0.1.1` | Não |
| `auth_passkey_portal` | Portal de chaves de acesso | `19.0.1.0` | Não |
| `auth_password_policy` | Política de senha | `19.0.1.0` | Não |
| `auth_password_policy_portal` | Suporte à política de senha para registro | `19.0.1.0` | Não |
| `auth_password_policy_signup` | Suporte à política de senha para registro | `19.0.1.0` | Não |
| `auth_signup` | Inscrever-se | `19.0.1.0` | Não |
| `auth_totp` | Autenticação de dois fatores (TOTP) | `19.0.1.0` | Não |
| `auth_totp_mail` | E-mail de convite para 2FA | `19.0.1.0` | Não |
| `auth_totp_portal` | TOTPortal | `19.0.1.0` | Não |
| `barcodes` | Código de Barras | `19.0.2.0` | Não |
| `barcodes_gs1_nomenclature` | Código de barras - Nomenclatura GS1 | `19.0.1.0` | Não |
| `base` | Base | `19.0.1.3` | Não |
| `base_address_extended` | Endereços estendidos | `19.0.1.1` | Não |
| `base_automation` | Regras de automação | `19.0.1.0` | Não |
| `base_geolocalize` | Geolocalização dos parceiros | `19.0.2.1` | Não |
| `base_iban` | IBAN de contas bancárias | `19.0.1.0` | Não |
| `base_import` | Importar base | `19.0.2.0` | Não |
| `base_import_module` | Módulo de importação de base | `19.0.1.0` | Não |
| `base_install_request` | Base - Solicitação de instalação de módulo | `19.0.1.0` | Não |
| `base_setup` | Ferramentas de configuração inicial | `19.0.1.0` | Não |
| `base_sparse_field` | Campos esparsos | `19.0.1.0` | Não |
| `bus` | IM Bus | `19.0.1.0` | Não |
| `calendar` | Calendário | `19.0.1.1` | Sim |
| `calendar_sms` | Calendário - SMS | `19.0.1.1` | Não |
| `certificate` | Certificado | `19.0.0.1` | Não |
| `contacts` | Contatos | `19.0.1.0` | Sim |
| `crm` | CRM | `19.0.1.9` | Sim |
| `crm_iap_enrich` | Enriquecimento de leads | `19.0.1.1` | Não |
| `crm_iap_mine` | Geração de leads | `19.0.1.2` | Não |
| `crm_sms` | SMS em CRM | `19.0.1.1` | Não |
| `digest` | Resumos de KPI | `19.0.1.1` | Não |
| `google_gmail` | Google Gmail | `19.0.1.2` | Não |
| `hr` | Funcionários | `19.0.1.1` | Sim |
| `hr_attendance` | Controle de Presença | `19.0.2.0` | Sim |
| `hr_calendar` | Exibir horário de trabalho no calendário | `19.0.1.0` | Não |
| `hr_expense` | Despesas | `19.0.2.1` | Sim |
| `hr_holidays` | Folgas | `19.0.1.6` | Sim |
| `hr_holidays_attendance` | RH - Controle de Presença - Folga | `19.0.1.0` | Não |
| `hr_holidays_homeworking` | Férias com trabalho remoto | `19.0.1.0` | Não |
| `hr_homeworking` | Trabalho remoto | `19.0.2.0` | Não |
| `hr_homeworking_calendar` | Trabalho remoto com calendário | `19.0.1.0` | Não |
| `hr_hourly_cost` | Salário do funcionário por hora | `19.0.1.0` | Não |
| `hr_org_chart` | RH - Organograma | `19.0.1.0` | Não |
| `hr_skills` | Gestão de habilidades | `19.0.1.0` | Sim |
| `hr_timesheet` | Logs de tarefas | `19.0.1.0` | Não |
| `hr_timesheet_attendance` | Planilhas de horas/relatórios de presença | `19.0.1.1` | Não |
| `html_editor` | Editor de HTML | `19.0.1.0` | Não |
| `http_routing` | Roteamento – Web | `19.0.1.0` | Não |
| `iap` | Compras dentro do aplicativo (IAP) | `19.0.1.1` | Não |
| `iap_crm` | IAP/CRM | `19.0.1.0` | Não |
| `iap_mail` | IAP/E-mail | `19.0.1.0` | Não |
| `mail` | Mensagens | `19.0.1.19` | Sim |
| `mail_bot` | OdooBot | `19.0.1.2` | Não |
| `mail_bot_hr` | OdooBot - RH | `19.0.1.0` | Não |
| `microsoft_outlook` | Microsoft Outlook | `19.0.1.1` | Não |
| `onboarding` | Caixa de ferramentas de integração | `19.0.1.2` | Não |
| `partner_autocomplete` | Preenchimento automático de parceiro | `19.0.1.1` | Não |
| `payment` | Mecanismo de pagamento | `19.0.2.0` | Não |
| `phone_validation` | Validação de números de telefone | `19.0.2.1` | Não |
| `portal` | Portal do cliente | `19.0.1.0` | Não |
| `portal_rating` | Avaliação no portal | `19.0.1.0` | Não |
| `privacy_lookup` | Privacidade | `19.0.1.0` | Não |
| `product` | Produtos e listas de preços | `19.0.1.2` | Não |
| `project` | Projetos | `19.0.1.4` | Sim |
| `project_account` | Projeto - Financeiro | `19.0.1.0` | Não |
| `project_hr_expense` | Projeto - Despesas | `19.0.1.0` | Não |
| `project_hr_skills` | Projeto - Habilidades | `19.0.1.0` | Não |
| `project_purchase` | Projetos - Compras | `19.0.1.0` | Não |
| `project_purchase_stock` | Projeto – Compras – Estoque | `19.0.1.0` | Não |
| `project_sale_expense` | Projeto - Venda - Despesa | `19.0.1.0` | Não |
| `project_sms` | Projeto - SMS | `19.0.1.1` | Não |
| `project_stock` | Estoque do projeto | `19.0.1.0` | Não |
| `project_stock_account` | Conta de estoque do projeto | `19.0.1.0` | Não |
| `project_timesheet_holidays` | Planilha de horas quando em folga | `19.0.1.0` | Não |
| `project_todo` | Lista de Tarefas | `19.0.1.0` | Sim |
| `purchase` | Compras | `19.0.1.2` | Sim |
| `purchase_edi_ubl_bis3` | Importação/Exportação de pedidos eletrônicos com UBL | `19.0.1.0` | Não |
| `purchase_stock` | Compras - Estoque | `19.0.1.2` | Não |
| `rating` | Avaliação do cliente | `19.0.1.1` | Não |
| `resource` | Recurso | `19.0.1.1` | Não |
| `resource_mail` | E-mail de recurso | `19.0.1.0` | Não |
| `rpc` | Pontos de extremidade RPC | `19.0.1.0` | Não |
| `sale` | Vendas | `19.0.1.2` | Não |
| `sale_crm` | De oportunidade para cotação | `19.0.1.0` | Não |
| `sale_edi_ubl` | Importar pedidos eletrônicos com a UBL | `19.0.1.0` | Não |
| `sale_expense` | Despesas de vendas | `19.0.1.0` | Não |
| `sale_management` | Vendas | `19.0.1.0` | Sim |
| `sale_pdf_quote_builder` | Criador de cotações de vendas em PDF | `19.0.1.0` | Não |
| `sale_project` | Vendas - Projeto | `19.0.1.0` | Não |
| `sale_project_stock` | Projeto de venda - Estoque de venda | `19.0.1.0` | Não |
| `sale_project_stock_account` | Conta de estoque do projeto da venda | `19.0.1.0` | Não |
| `sale_purchase` | Vendas – Compras | `19.0.1.0` | Não |
| `sale_purchase_project` | Venda – Compra – Projeto | `19.0.1.0` | Não |
| `sale_purchase_stock` | PSE Vendas <-> Compras | `19.0.1.0` | Não |
| `sale_service` | Vendas - Serviço | `19.0.1.0` | Não |
| `sale_sms` | Venda - SMS | `19.0.1.0` | Não |
| `sale_stock` | Vendas e gestão de armazém | `19.0.1.0` | Não |
| `sale_timesheet` | Vendas – Planilha de Horas | `19.0.1.0` | Não |
| `sales_team` | Equipes de vendas | `19.0.1.1` | Não |
| `sms` | Gateway de SMS | `19.0.3.0` | Não |
| `snailmail` | Correios (Snail Mail) | `19.0.0.4` | Não |
| `snailmail_account` | Correio - Conta | `19.0.0.1` | Não |
| `spreadsheet` | Planilha | `19.0.1.0` | Não |
| `spreadsheet_account` | Fórmulas de contabilidade em Planilhas | `19.0.1.0` | Não |
| `spreadsheet_dashboard` | Painel de planilha | `19.0.1.0` | Não |
| `spreadsheet_dashboard_account` | Painel de planilha para financeiro | `19.0.1.0` | Não |
| `spreadsheet_dashboard_hr_expense` | Painel de planilha para despesas | `19.0.1.0` | Não |
| `spreadsheet_dashboard_hr_timesheet` | Painel de planilha para planilha de horas | `19.0.1.0` | Não |
| `spreadsheet_dashboard_sale` | Painel de planilha para vendas | `19.0.1.0` | Não |
| `spreadsheet_dashboard_sale_timesheet` | Painel de planilha para planilha de horas | `19.0.1.0` | Não |
| `spreadsheet_dashboard_stock_account` | Painel de planilha para estoque | `19.0.1.0` | Não |
| `stock` | Inventário | `19.0.1.1` | Sim |
| `stock_account` | WMS Financeiro | `19.0.1.1` | Não |
| `stock_sms` | Estoque - SMS | `19.0.1.0` | Não |
| `uom` | Unidade de medida | `19.0.1.0` | Não |
| `utm` | Rastreadores UTM | `19.0.1.1` | Não |
| `web` | Web | `19.0.1.0` | Não |
| `web_hierarchy` | Hierarquia da web | `19.0.1.0` | Não |
| `web_tour` | Tours | `19.0.1.0` | Não |
| `web_unsplash` | Biblioteca de imagens Unsplash | `19.0.1.1` | Não |

---

## 5. Observações sobre Branch `19.0` (OCA)

- Em `OCA/queue` (`19.0`), os módulos `queue_job` e `queue_job_subscribe` estão migrados e instalados; os submódulos auxiliares `queue_job_batch`, `queue_job_cron` e `base_import_async` ainda constam como `installable: False` na branch `19.0` da OCA.
- Em `OCA/rest-framework` (`19.0`), o módulo moderno **`fastapi`** está migrado e instalado (junto com `endpoint`, `endpoint_auth_api_key` e `endpoint_route_handler` de `OCA/web-api`); o legado `base_rest` ainda consta como `installable: False` na `19.0`.
- O arquivo `config/odoo.conf` já está configurado com `server_wide_modules = base,web,queue_job` e limites de memória/tempo adequados para o conjunto completo de módulos.
- Todas as dependências Python (incluindo `nfelib`, `erpbrasil.*`, `brazilfiscalreport`, `fastapi`, `py3o`, `ofxparse`, `pysftp`, `packaging`, etc.) são instaladas via [`Dockerfile`](./Dockerfile) e [`requirements.txt`](./requirements.txt).
