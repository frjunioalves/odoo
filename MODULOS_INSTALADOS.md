# Módulos Instalados — Odoo Community 20.0

Documento gerado com base nos módulos atualmente instalados no banco de dados **`teste`** e nos módulos presentes na pasta [`addons/`](./addons).

## Resumo do Ambiente

| Item | Valor |
| --- | --- |
| **Versão do Odoo** | `20.0` (Community) |
| **Banco de dados** | `teste` |
| **Total de módulos instalados no banco** | **107** |
| — Aplicativos principais (menu de Apps) | **9** |
| — Módulos extras instalados (`addons/`) | **32** (2 OCA + 20 Odoo Mates + 10 MuK IT) |
| — Módulos nativos do Odoo instalados | **75** |
| **Módulos em `addons/` não instalados no banco** | **3** (temas alternativos) |

---

## 1. Aplicativos Principais (Menu de Apps)

Estes são os **9 aplicativos principais** (`application = True`) visíveis diretamente no menu de apps do Odoo:

| Módulo técnico | Nome | Origem | Versão | O que faz |
| --- | --- | --- | --- | --- |
| `account` | Faturamento | Odoo S.A. | `20.0.1.6` | Emissão de faturas de clientes, contas de fornecedores, pagamentos e diários financeiros base. |
| `om_account_accountant` | Financeiro Odoo 20 Community | Odoo Mates | `20.0.1.7.17` | Pacote completo de contabilidade para Odoo Community (relatórios financeiros, ativos, orçamentos, conciliação, fluxo de caixa, OCR de contas e painéis). |
| `helpdesk_mgmt` | Helpdesk Management | OCA | `20.0.1.0.0` | Central de atendimento e gestão de chamados (tickets em Kanban, equipes, etapas, categorias, tags, e-mail e portal do cliente). |
| `mail` | Mensagens (Discuss) | Odoo S.A. | `20.0.1.19` | Chat interno, canais de conversa, notificações, chatter nos registros e gateway de e-mail. |
| `hr` | Funcionários | Odoo S.A. | `20.0.1.1` | Diretório central de colaboradores, departamentos, cargos e organograma. |
| `hr_skills` | Gestão de Habilidades | Odoo S.A. | `20.0.1.0` | Registro de competências, formações, experiências e currículo dos funcionários. |
| `stock` | Inventário | Odoo S.A. | `20.0.1.1` | Gestão de armazéns, movimentações de estoque, recebimentos, entregas e ajustes de inventário. |
| `project` | Projeto | Odoo S.A. | `20.0.1.4` | Gestão de projetos e tarefas em Kanban, prazos, responsáveis, etapas e colaboração. |
| `project_todo` | Lista de Tarefas (To-Do) | Odoo S.A. | `20.0.1.0` | Anotações rápidas e listas pessoais de tarefas convertíveis em tarefas de projeto. |

---

## 2. Módulos Extras Instalados (`addons/`)

Ao todo, **32 módulos** da pasta `addons/` estão instalados e ativos no banco `teste`.

### 2.1 OCA — Helpdesk (2 módulos)

| Módulo técnico | Nome | Versão | Licença | O que faz |
| --- | --- | --- | --- | --- |
| `helpdesk_mgmt` | Helpdesk Management | `20.0.1.0.0` | AGPL-3 | Sistema completo de Helpdesk: abertura e acompanhamento de tickets, equipes, etapas em Kanban, categorias, canais, tags e visualização pelo Portal do Cliente. |
| `helpdesk_mgmt_project` | Helpdesk Project | `20.0.1.0.0` | AGPL-3 | Integra o Helpdesk ao app **Projetos**, permitindo vincular chamados diretamente a projetos, tarefas e marcos (*milestones*). |

### 2.2 Odoo Mates — Contabilidade Community (20 módulos)

| Módulo técnico | Nome | Versão | Licença | O que faz |
| --- | --- | --- | --- | --- |
| `om_account_accountant` | Financeiro Odoo 20 Community | `20.0.1.7.17` | LGPL-3 | Módulo agregador que instala e integra toda a suíte contábil da Odoo Mates no Community. |
| `accounting_pdf_reports` | Relatórios Financeiros Contábeis | `20.0.2.2.17` | LGPL-3 | Gera relatórios contábeis em PDF: Balanço Patrimonial, DRE (Lucros e Perdas), Fluxo de Caixa, Razão Geral, Balancete, Razão de Parceiros, Contas a Receber/Pagar por vencimento, Impostos e Auditoria de Diários. |
| `om_account_daily_reports` | Livro-Caixa, Livro Diário e Livro de Banco | `20.0.1.0.11` | LGPL-3 | Emite relatórios diários de Livro-Caixa (*Cash Book*), Livro Diário (*Day Book*) e Livro de Banco (*Bank Book*). |
| `om_print_journal_entry` | Impressão de Lançamentos Contábeis | `20.0.1.1.2` | LGPL-3 | Permite imprimir lançamentos contábeis (*Journal Entries*), comprovantes de diário e resumos de impostos em PDF. |
| `om_account_asset` | Gestão de Ativos | `20.0.2.4.14` | LGPL-3 | Controle de ativos imobilizados e despesas/receitas diferidas, com cálculo automático de depreciação. |
| `om_account_budget` | Gestão de Orçamentos | `20.0.2.3.8` | LGPL-3 | Criação e acompanhamento de orçamentos (previsto × realizado) vinculados a contas analíticas e financeiras. |
| `om_account_reconcile` | Reconciliação Bancária | `20.0.1.1.11` | LGPL-3 | Reconciliação bancária e de lançamentos contábeis, modelos de reconciliação e conciliação automática. |
| `om_account_bank_statement_import` | Importação de Extratos Bancários | `20.0.1.0.10` | LGPL-3 | Importa extratos bancários nos formatos CAMT, MT940, OFX, QIF, CSV e Excel. |
| `om_account_bill_ocr` | OCR de Contas de Fornecedor | `20.0.1.0.4` | LGPL-3 | Extrai automaticamente dados de contas de fornecedores (fornecedor, número, datas, totais, impostos e itens) a partir de PDFs, digitalizações e fotos, localmente no servidor. |
| `om_account_cash_forecast` | Previsão de Caixa | `20.0.1.0.6` | LGPL-3 | Projeta o saldo de caixa semanal ou mensal com base em faturas, contas a pagar e recebimentos/pagamentos esperados. |
| `om_account_followup` | Acompanhamento de Clientes (Cobrança) | `20.0.1.3.10` | LGPL-3 | Gestão de inadimplência: níveis de cobrança, lembretes por e-mail/carta/WhatsApp, promessas de pagamento, disputas e extratos do cliente (PDF/Excel). |
| `om_account_check_printing` | Impressão de Cheques | `20.0.1.1.4` | LGPL-3 | Formatos configuráveis para impressão de cheques de qualquer banco. |
| `om_fiscal_year` | Exercício Fiscal e Data de Travamento | `20.0.1.4.6` | LGPL-3 | Define períodos de exercício fiscal, fechamento de ano e datas de bloqueio (*Lock Dates*) para impedir alterações em períodos encerrados. |
| `om_recurring_payments` | Pagamentos Recorrentes | `20.0.1.1.4` | LGPL-3 | Automatiza o lançamento periódico de pagamentos recorrentes (aluguéis, assinaturas, contas fixas). |
| `om_currency_rate_update` | Taxas de Câmbio Automáticas | `20.0.1.1.4` | LGPL-3 | Atualiza cotações de moedas automaticamente via BCE, Frankfurter, Open Exchange Rates, ExchangeRate-API e bancos centrais. |
| `om_currency_revaluation` | Reavaliação Cambial | `20.0.1.0.10` | LGPL-3 | Reavalia saldos em aberto em moeda estrangeira pela taxa de fechamento, apurando ganhos e perdas cambiais não realizados. |
| `om_spreadsheet_account` | Painéis Financeiros | `20.0.1.0.13` | LGPL-3 | Adiciona dashboards financeiros no app Painéis: visão geral, DRE, balanço, contas a receber/pagar, banco e caixa. |
| `om_spreadsheet_account_asset` | Painel de Ativos | `20.0.1.0.5` | LGPL-3 | Dashboard de ativos no app Painéis (valor bruto, depreciação acumulada e valor contábil). |
| `om_spreadsheet_account_budget` | Painel de Orçamentos | `20.0.1.0.3` | LGPL-3 | Dashboard de orçamentos no app Painéis (despesas e receitas planejadas, esperadas e realizadas). |
| `om_spreadsheet_account_followup` | Painel de Cobranças e Previsão de Caixa | `20.0.1.0.4` | LGPL-3 | Dashboard consolidando saldos vencidos, acompanhamentos de clientes e previsão de recebimentos/pagamentos. |

### 2.3 MuK IT — Tema Backend e Interface (10 módulos)

| Módulo técnico | Nome | Versão | Licença | O que faz |
| --- | --- | --- | --- | --- |
| `muk_web_theme` | MuK Backend Theme | `20.0.1.5.7` | LGPL-3 | Tema moderno para o backend do Odoo Community (estilo próximo ao Enterprise), reunindo os módulos de UI abaixo. |
| `muk_web_appsbar` | MuK AppsBar | `20.0.1.2.10` | LGPL-3 | Adiciona barra lateral fixa de navegação rápida entre aplicativos na tela principal. |
| `muk_web_chatter` | MuK Chatter | `20.0.1.5.12` | LGPL-3 | Permite configurar posição e opções adicionais do chatter (lateral ou abaixo do formulário). |
| `muk_web_colors` | MuK Colors | `20.0.1.0.25` | LGPL-3 | Permite personalizar a paleta de cores da interface (modo claro/escuro e cores da marca). |
| `muk_web_dialog` | MuK Dialog | `20.0.1.0.20` | LGPL-3 | Adiciona botão para maximizar/alternar tamanho de janelas modais (diálogos). |
| `muk_web_group` | MuK Groups | `20.0.1.0.15` | LGPL-3 | Adiciona atalhos para expandir ou recolher todos os grupos de uma visualização de uma só vez. |
| `muk_web_list_column` | MuK List Columns | `20.0.1.0.11` | LGPL-3 | Salva automaticamente a largura personalizada das colunas nas visualizações em lista. |
| `muk_web_list_mode` | MuK List Mode | `20.0.1.1.3` | LGPL-3 | Permite alternar o modo de edição/visualização diretamente nas listas. |
| `muk_web_refresh` | MuK Refresh | `20.0.1.1.21` | LGPL-3 | Permite atualizar views manualmente, automaticamente por intervalo ou disparado pelo backend. |
| `muk_web_utils` | MuK Web Utils | `20.0.1.2.20` | LGPL-3 | Biblioteca de utilitários compartilhados pelos módulos de interface da suíte MuK. |

---

## 3. Módulos Nativos do Odoo Instalados

Além dos módulos extras, há **75 módulos nativos** do Odoo 20.0 instalados (entre apps principais, integrações entre apps e módulos técnicos de suporte).

### 3.1 Financeiro, Faturamento, Pagamentos e Localização Brasil (11 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `account` | Faturamento | Núcleo de faturamento, faturas de cliente/fornecedor, impostos e pagamentos. |
| `l10n_br` | Financeiro - Brasil | Localização contábil brasileira (plano de contas brasileiro, impostos padrão e campos fiscais básicos). |
| `l10n_latam_invoice_document` | Documento LATAM | Suporte a tipos de documentos fiscais usados na América Latina. |
| `account_check_printing` | Base para Impressão de Cheques | Infraestrutura base para emissão e impressão de cheques em pagamentos. |
| `account_debit_note` | Notas de Débito | Permite gerar notas de débito vinculadas a faturas existentes. |
| `account_edi_ubl_cii` | Faturas Eletrônicas UBL/CII | Importação e exportação de faturas eletrônicas nos padrões internacionais UBL e CII. |
| `account_payment` | Pagamento - Conta | Integra faturas ao motor de pagamentos, permitindo que clientes paguem faturas pelo Portal. |
| `account_qr_code_emv` | QR Code EMV | Geração de QR Codes de pagamento no padrão EMV em faturas. |
| `account_qr_code_sepa` | QR Code SEPA | Geração de QR Codes de transferência bancária no padrão europeu SEPA. |
| `analytic` | Contabilidade Analítica | Contas e planos analíticos para rateio de custos e receitas por centro de custo ou projeto. |
| `payment` | Mecanismo de Pagamento | Motor genérico que serve de base para provedores/gateways de pagamento online. |

### 3.2 Estoque, Produtos e Logística (7 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `stock` | Inventário | Controle completo de estoque, depósitos, locais, transferências e inventário físico. |
| `stock_account` | Contabilidade WMS | Integra movimentações de estoque com avaliação de estoque e lançamentos contábeis. |
| `stock_sms` | Estoque - SMS | Envia notificações por SMS aos clientes quando uma entrega/movimentação é concluída. |
| `barcodes` | Código de Barras | Suporte à leitura e interpretação de códigos de barras no Odoo. |
| `barcodes_gs1_nomenclature` | Nomenclatura GS1 | Interpretação de códigos de barras no padrão GS1-128 (lotes, validades, quantidades). |
| `product` | Produtos e Listas de Preços | Cadastro mestre de produtos, variantes, categorias e listas de preços. |
| `uom` | Unidades de Medida | Cadastro e conversão entre unidades de medida (un, kg, caixa, hora, etc.). |

### 3.3 Projetos e Tarefas (7 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `project` | Projeto | Gestão de projetos, tarefas, etapas, subtarefas, marcos e compartilhamento com clientes. |
| `project_todo` | Lista de Tarefas | Memorandos e tarefas pessoais rápidas para organização individual. |
| `project_account` | Conta do Projeto | Integra projetos à contabilidade analítica para apurar custos, receitas e rentabilidade. |
| `project_hr_skills` | Projeto - Habilidades | Permite filtrar e associar habilidades de funcionários às tarefas de projeto. |
| `project_sms` | Projeto - SMS | Envio automático de SMS quando uma tarefa ou projeto muda de estágio. |
| `project_stock` | Estoque do Projeto | Vincula transferências e materiais de estoque diretamente a projetos. |
| `project_stock_account` | Estoque e Analítica do Projeto | Aplica contabilidade analítica às movimentações de estoque vinculadas a projetos. |

### 3.4 Recursos Humanos e Recursos (4 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `hr` | Funcionários | Cadastro de colaboradores, departamentos, gestores e estrutura organizacional. |
| `hr_skills` | Gestão de Habilidades | Habilidades, níveis de proficiência e histórico profissional/acadêmico dos colaboradores. |
| `resource` | Recurso | Calendários de trabalho, cargas horárias e disponibilidade de recursos humanos ou físicos. |
| `resource_mail` | E-mail de Recursos | Integra notificações e chatter aos recursos cadastrados. |

### 3.5 Comunicação, E-mail, SMS e Portal (12 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `mail` | Mensagens | Chat, canais, envio/recebimento de e-mails, atividades agendadas e histórico (chatter). |
| `mail_bot` | OdooBot | Assistente automático inicial do chat para orientar novos usuários. |
| `mail_bot_hr` | OdooBot - RH | Ponte entre o OdooBot e os dados de RH (status/informações do funcionário). |
| `bus` | IM Bus | Barramento de mensagens em tempo real via WebSocket (chat, notificações ao vivo). |
| `google_gmail` | Google Gmail | Autenticação OAuth para envio e recebimento de e-mails usando contas Google/Gmail. |
| `microsoft_outlook` | Microsoft Outlook | Autenticação OAuth para envio e recebimento de e-mails via Microsoft 365 / Outlook. |
| `sms` | Gateway de SMS | Infraestrutura para envio de mensagens de texto SMS a partir do Odoo. |
| `phone_validation` | Validação de Telefones | Validação e formatação internacional automática de números de telefone. |
| `portal` | Portal do Cliente | Área web externa onde clientes acessam faturas, projetos, tarefas e chamados de Helpdesk. |
| `portal_discuss` | Mensagens no Portal | Permite troca de mensagens e comentários entre clientes e equipe diretamente no Portal. |
| `portal_rating` | Avaliação do Portal | Permite que clientes avaliem atendimentos/tarefas diretamente pelo Portal. |
| `rating` | Avaliações do Cliente | Motor de coleta e acompanhamento de satisfação do cliente (estrelas/carinhas). |

### 3.6 Planilhas e Painéis (5 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `spreadsheet` | Planilhas | Motor de planilhas integrado ao Odoo com fórmulas conectadas a dados em tempo real. |
| `spreadsheet_account` | Fórmulas Financeiras | Adiciona fórmulas contábeis (saldo de contas, débitos, créditos) às planilhas do Odoo. |
| `spreadsheet_dashboard` | Painel de Planilhas | Aplicativo **Painéis** para visualização de dashboards interativos baseados em planilhas. |
| `spreadsheet_dashboard_account` | Painel Financeiro | Dashboards financeiros base (faturamento e indicadores contábeis) no app Painéis. |
| `spreadsheet_dashboard_stock_account` | Painel de Estoque/Contabilidade | Dashboards de avaliação e movimentação de estoque no app Painéis. |

### 3.7 Automação, Produtividade e Vendas (4 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `base_automation` | Regras de Automação | Permite criar automações sem código (disparadores, ações automáticas, envio de alertas/e-mails). |
| `digest` | Resumos de KPI | Envia e-mails periódicos com resumo dos principais indicadores de desempenho da empresa. |
| `mysubscription` | Minhas Assinaturas | Módulo backend interno do Odoo para gestão de assinatura da instância/serviços. |
| `base_address_extended` | Endereços Estendidos | Adiciona campos estruturados de endereço (rua, número, complemento) — usado pela localização Brasil. |

### 3.8 Autenticação, Segurança e Privacidade (7 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `auth_signup` | Cadastro de Usuários | Permite cadastro, convite por e-mail e redefinição de senha para usuários internos e de portal. |
| `auth_totp` | Autenticação em Dois Fatores (2FA) | Adiciona login com código TOTP (Google Authenticator, Authy, etc.). |
| `auth_totp_mail` | Convite 2FA por E-mail | Permite enviar convites por e-mail incentivando/exigindo ativação do 2FA. |
| `auth_totp_portal` | 2FA no Portal | Habilita autenticação em dois fatores também para usuários externos do Portal. |
| `auth_passkey` | Chaves de Acesso (Passkeys) | Login sem senha usando WebAuthn/Passkeys (biometria, chave física, gerenciador de senhas). |
| `auth_passkey_portal` | Passkeys no Portal | Habilita login com Passkeys para usuários externos do Portal. |
| `privacy_lookup` | Privacidade | Ferramenta para localizar e anonimizar dados pessoais de um titular (apoio a LGPD/GDPR). |

### 3.9 Núcleo, Web, Relatórios e Ferramentas Técnicas (18 módulos)

| Módulo técnico | Nome | O que faz |
| --- | --- | --- |
| `base` | Base | Núcleo fundamental do Odoo (usuários, empresas, parceiros, moedas, permissões e ORM). |
| `base_setup` | Configuração Inicial | Tela central de **Configurações** gerais do sistema. |
| `base_import` | Importação de Dados | Assistente para importar planilhas CSV e Excel em qualquer tabela/modelo do Odoo. |
| `base_import_module` | Importação de Módulos | Permite importar módulos de dados/temas via arquivo ZIP diretamente pela interface. |
| `base_install_request` | Solicitação de Instalação | Permite que usuários sem perfil admin solicitem a instalação de novos apps. |
| `base_report_wkhtmltox` | Renderização PDF (`wkhtmltopdf`) | Motor responsável por gerar documentos e relatórios em PDF/imagem. |
| `web` | Web | Cliente web principal do Odoo (views Kanban, lista, formulário, gráficos, pivô, calendário). |
| `web_hierarchy` | Hierarquia da Web | Componente visual de organograma/árvore hierárquica (usado em Funcionários, por exemplo). |
| `web_tour` | Tours | Guias interativos passo a passo na interface e suporte a testes automatizados de UI. |
| `web_unsplash` | Biblioteca Unsplash | Integração para buscar imagens gratuitas do Unsplash diretamente no editor/interface. |
| `html_editor` | Editor HTML | Editor rico de texto/HTML usado em descrições, e-mails, notas e tarefas. |
| `http_routing` | Roteamento Web | Gerenciamento de URLs amigáveis, idiomas em rotas e páginas de erro HTTP. |
| `onboarding` | Caixa de Ferramentas de Onboarding | Banners e checklists de configuração inicial nos aplicativos. |
| `api_doc` | Documentação de API | Documentação interativa dos endpoints de API do Odoo 20. |
| `rpc` | Endpoints RPC | Endpoints de comunicação remota (JSON-RPC / XML-RPC) para integrações externas. |
| `iap` | Compras In-App (IAP) | Base técnica para serviços sob demanda (créditos de SMS, preenchimento automático, etc.). |
| `iap_mail` | IAP / E-mail | Integração entre serviços IAP e o módulo de mensagens/e-mail. |
| `partner_autocomplete` | Preenchimento Automático de Parceiros | Sugere e preenche dados cadastrais de empresas automaticamente ao digitar o nome/CNPJ. |

---

## 4. Módulos Presentes em `addons/` mas NÃO Instalados no Banco

Os **3 módulos** abaixo já estão baixados na pasta [`addons/`](./addons), porém **não estão instalados** no banco `teste` (pois o tema visual ativo atualmente é o `muk_web_theme`):

| Módulo técnico | Nome | Autor | Versão | O que faz |
| --- | --- | --- | --- | --- |
| `code_backend_theme` | Code Backend Theme | Cybrosys Techno Solutions | `20.0.1.0.0` | Tema alternativo moderno para o backend do Odoo 20. |
| `vista_backend_theme` | Vista Backend Theme | Cybrosys Techno Solutions | `20.0.1.0.0` | Outro tema alternativo para o backend do Odoo 20. |
| `web_responsive` | Web Responsive | OCA | `20.0.1.0.1` | Interface responsiva e menu de aplicativos em tela cheia da OCA para Odoo Community. |

> **Dica:** Evite ativar mais de um tema de backend simultaneamente (`muk_web_theme`, `code_backend_theme`, `vista_backend_theme` ou `web_responsive`), pois temas costumam conflitar entre si na interface.
