# Documento de Handover Técnico — Automação Intercompany

**Repositório:** `automation-intercompany` (`origin`: `https://github.com/StefanyCapgemini/automation-intercompany.git`)  
**Branch principal:** `main`  
**Data da transição:** 30/11/2026  

Este documento consolida arquitetura, mapa de arquivos, regras de negócio, build/empacotamento, testes, pontos de atenção e backlog técnico para que um novo desenvolvedor assuma a manutenção e evolução do projeto rapidamente.

---

## 1. Visão Geral do Projeto

O repositório centraliza as automações do processo de fechamento contábil **Intercompany** (Telefônica / Vivo), estruturadas em **três frentes**:

1. **Aplicativo Desktop Windows (`app.py` — Flet):** captura, descompacta, versiona e organiza arquivos na pasta de rede corporativa (`\\brtssisp003\bbb0133$\2 - Intercompany`), integrando-se ao **Microsoft Outlook clássico (via COM)** e à pasta local **`Downloads`** (para arquivos baixados do SharePoint/Teams/Portal).
2. **Painel de Controle na Nuvem (`databricks_painel/` — Streamlit / Databricks Apps + Delta Lake):** interface web da Fase 2 para acompanhamento, filtros, recálculo de fórmulas e validação Silver/Gold de:
   - **Item 7:** Eliminação Patrimonial
   - **Item 8:** Eliminação de Resultado
   - **Item 9:** Composições Gerais e Elimináveis — Patrimonial
3. **Fluxos Power Automate (`power-automate/` e raiz):** pacotes exportados em `.zip` para monitoramento/controle (`monitoramentodocSAP_20261130133512.zip`, `conciliações_20261130135723.zip`, `navigator_20261130140500.zip` e `controlebatchsreceita_20261127125726.zip`), documentados em [guia-desenvolvedor-power-automate.md](guia-desenvolvedor-power-automate.md).

---

## 2. Stakeholders e Contatos

Organograma e papéis registrados em [time-intercompany.md](time-intercompany.md) e nos documentos funcionais:

| Papel | Nome | Responsabilidade |
| :--- | :--- | :--- |
| **Diretoria / Aprovação** | Ana Paula Franco De Ramos | Aprovação executiva |
| **Gerência / Aprovação** | Heloisa Rosa Dos Santos | Aprovação e governança |
| **Coordenação Funcional** | Renata Barbosa | Escopo e documentos funcionais |
| **Analistas (Negócio / UAT)** | Beatriz Santos De Sena, Mayara Romualdo De Souza | Operação e validação de negócio |
| **Consultoras (Negócio / UAT)** | Thais De Carvalho Soares Ifanger, Cibele De Camargo Martins | Operação e validação de negócio |
| **Referência Databricks** | João Eduardo Furtado Fragoso | Referência de processos Databricks Intercompany |
| **Consultoria (Capgemini)** | Stefani (`StefanyCapgemini/automation-intercompany`) | Desenvolvimento / integração Power Automate |

---

## 3. Mapa do Repositório

### 3.1. Raiz — Aplicativo Desktop (Fase 1 / Captura)

| Arquivo / Pasta | Função |
| :--- | :--- |
| `app.py` | Interface desktop em **Flet (`1.0.3`)** com 7 ações, status visual e log de sessão (até 300 linhas). Carrega os módulos dinamicamente via `importlib.util`. |
| `eliminacao-patrimonial.py` | Captura anexos de e-mails de *Eliminação Patrimonial* no Outlook e salva na rede. |
| `eliminacao-resultado.py` | Captura anexos de e-mails de *Eliminação Resultado* no Outlook e salva na rede. |
| `composicao-geral.py` | Captura anexos de e-mails de *Composição de Saldo (Patrimonial/Resultado)* no Outlook. |
| `quadro-resumo-patrimonial.py` | Captura anexos `.xlsx` e `.zip` de *Quadro Resumo* no Outlook e distribui por empresa cadastrada. |
| `conciliacao-intercompany.py` | Move arquivos de *Conciliação Intercompany* baixados em `Downloads` para a rede (novo fluxo SharePoint/Teams). |
| `acessar-validator.py` | Move arquivos do *Navigator* baixados em `Downloads` para a rede, descompactando `.zip` antes de mover e mantendo `Versões Anteriores`. |
| `outlook_sync.py` | Sincronização *Send/Receive All* no Outlook via COM (`win32com.client`, timeout 300s). |
| `company_folder.py` | Criação de `Checklist` / `Versões Anteriores` e versionamento automático (`_V<n>`). |
| `attachment_archive.py` | Extração segura de `.zip` (com proteção contra *Zip Slip*), remoção pós-extração e retorno da lista de arquivos extraídos. |
| `Abrir-Automacao.bat` | Atalho Windows para executar `app.py` usando `.venv`. |
| `gerar-executavel.ps1` | Script PowerShell que empacota o app desktop com PyInstaller (`--onefile --windowed`). |
| `requirements-app.txt` / `requirements-build.txt` | Dependências do app (`flet[desktop]==1.0.3`, `pywin32>=306`) e build (`pyinstaller==6.22.3`). |
| `dist-homologacao/` | Executáveis prontos para homologação (`automacao_intercompany.exe`, `automacao_intercompany_teste.exe` e seus `.zip`). |
| `build-homologacao/` | Artefatos intermediários do PyInstaller (inclui `automacao_intercompany.pkg`). |

> **Arquivos legados/auxiliares na raiz (não utilizados por `app.py`):**
> - `interno.py`: variação antiga de `eliminacao-resultado.py` (ainda retorna `int`).
> - `executar-rpa.ps1`: aponta para `rpa.py` (arquivo não existe mais no repositório).
> - `config/settings.json` e `config/routes.json`: protótipo inicial de configuração (as constantes atuais ficam nos próprios scripts).
> - `fluxo.md`: diagrama Mermaid inicial.

### 3.2. `databricks_painel/` — Painel Fase 2 (Databricks Apps / Streamlit)

| Arquivo | Função |
| :--- | :--- |
| `app.py` | Databricks App **autocontido** (Streamlit) com as 3 abas: Eliminação Patrimonial, Eliminação de Resultado e Composições Gerais e Elimináveis. |
| `app_databricks.py` | Cópia espelho de `app.py` — **deve ser mantida idêntica a `app.py`** após qualquer alteração. |
| `app.yaml` | Manifesto de execução do Databricks App (`streamlit run app.py` + vars `DATABRICKS_CATALOG=workspace`, `DATABRICKS_SCHEMA_SILVER=silver`, `DATABRICKS_SCHEMA_GOLD=gold`). |
| `excel_loader.py` | Leitor nativo XML/`zipfile` (sem depender de `openpyxl`) para `Painel Eliminação Patrimonial_08-2026.xlsx` e `Painel Eliminacao_Resultado_10-2026.xlsx`. |
| `pipeline_silver_gold.py` | Fórmulas oficiais Silver/Gold (Itens 7, 8 e 9), validador Silver e DDLs/MERGE SQL para Unity Catalog / Delta Lake. |
| `Notebook_Painel_Intercompany_Cloud.py` | Notebook Databricks Serverless que cria schemas/Volume e carrega as tabelas `silver` e views `gold`. |
| `state_patrimonial.json` / `state_resultado.json` | Snapshots JSON atualizados das bases Patrimonial (`08/2026`) e Resultado (`10/2026`). |
| `requirements.txt` | Dependências do Databricks App (`databricks-sdk`, `databricks-sql-connector`, `streamlit`). |

### 3.3. `tests/`, `documentacao/` e `power-automate/`

- **`tests/`:** 5 arquivos de testes unitários (**35 testes no total**), executáveis em Linux ou Windows sem precisar do Outlook instalado:
  - `test_relatorios_outlook.py` (Eliminação Patrimonial, Resultado e Composição Geral)
  - `test_quadro_resumo_patrimonial.py` (Quadro Resumo)
  - `test_conciliacao_intercompany.py` (Conciliação)
  - `test_acessar_validator.py` (Navigator)
  - `test_databricks_painel.py` (Painéis Databricks, loaders Excel, fórmulas Silver/Gold e filtro de calendário)
- **`documentacao/`:** documentos funcionais `.docx` (Fases 1 e 2), mapas mentais e fluxos em `mapas-mentais/`, atas em `meets/`, planilhas oficiais (`Painel Eliminação Patrimonial_08-2026.xlsx`, `Painel Eliminacao_Resultado_10-2026.xlsx`), organograma (`time-intercompany.md`) e guia do usuário (`guia-usuario-getting-started.md`).
- **`power-automate/`:** pacote `monitoramentodocSAP_20261130133512.zip` (além de `controlebatchsreceita_20261127125726.zip` na raiz).

---

## 4. Arquitetura e Regras — Aplicativo Desktop (`app.py`)

### 4.1. Padrão de execução e log
- Todos os módulos de captura/movimentação retornam **`ListaArquivosSalvos`** (subclasse de `list[str]`) contendo os caminhos relativos salvos a partir de `PASTA_DESTINO`.
- Em `app.py`, `executar_acao()` roda a função em thread secundária (`asyncio.to_thread`), inicializa COM quando `usar_com=True` (rotinas de Outlook) e exibe automaticamente no log:
  - `Processamento concluido. Arquivos salvos: <N>` seguido de `- <caminho relativo>` para cada arquivo; ou `Nenhum arquivo novo foi salvo.`
- **Base de rede padrão (todas as 6 rotinas):** `\\brtssisp003\bbb0133$\2 - Intercompany`.

### 4.2. Resumo técnico das 7 ações

| Botão em `app.py` | Módulo / Função | Origem | Extensões | Destino (relativo à base de rede) | ZIP e Versões |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Eliminação Patrimonial** | `eliminacao-patrimonial.py` → `salvar_anexos_dos_relatorios` | Outlook COM (`Inbox`) | `.xls`, `.xlsx`, `.csv`, `.xlsm`, `.zip` | `ANO_<yyyy>\<mm>_<yyyy>\APLICATIVO ELIMINAÇÃO\Eliminação Patrimonial\<cod1> x <cod2> - <emp1> x <emp2>` | Extrai/remove `.zip`; cria `Checklist` + `Versões Anteriores`; organiza `_V<n>` |
| **Eliminação Resultado** | `eliminacao-resultado.py` → `salvar_anexos_dos_relatorios` | Outlook COM (`Inbox`) | `.xls`, `.xlsx`, `.csv`, `.xlsm`, `.zip` | `ANO_<yyyy>\<mm>_<yyyy>\APLICATIVO ELIMINAÇÃO\Eliminação Resultado\<cod1> x <cod2> - <emp1> x <emp2>` | Extrai/remove `.zip`; cria `Checklist` + `Versões Anteriores`; organiza `_V<n>` |
| **Composição Geral** | `composicao-geral.py` → `salvar_anexos_dos_relatorios` | Outlook COM (`Inbox`) | `.xls`, `.xlsx`, `.csv`, `.xlsm`, `.zip` | `ANO_<yyyy>\<mm>_<yyyy>\COMPOSIÇÃO DE SALDOS\<cod>-<empresa>` | Extrai/remove `.zip`; cria `Checklist` + `Versões Anteriores`; organiza `_V<n>` |
| **Quadro Resumo** | `quadro-resumo-patrimonial.py` → `salvar_anexos_quadro_resumo` | Outlook COM (`Inbox`) | `.xlsx`, `.zip` (extrai `.xlsx` internos) | `ANO_<yyyy>\<mm>_<yyyy>\QUADRO RESUMO\<cod>-<empresa>` | Extrai `.xlsx` em temp; **sem subpastas** (remove `Versões Anteriores` legada); aplica `_V<n>` do assunto |
| **Navigator** | `acessar-validator.py` → `mover_arquivos_navigator` | `Path.home() / "Downloads"` | `.xls`, `.xlsx`, `.csv`, `.xlsm`, `.zip` | `ACCENTURE_NAVIGATOR\<yyyy>\<mm>_<yyyy>` | Descompacta `.zip` em temp **antes** de mover (remove `.zip` se só tiver arquivos Navigator); mantém `Versões Anteriores` |
| **Conciliações** | `conciliacao-intercompany.py` → `mover_arquivos_conciliacao` | `Path.home() / "Downloads"` | `.xls`, `.xlsx`, `.csv`, `.xlsm`, `.zip` | `ANO_<yyyy>\<mm>_<yyyy>\CONCILIAÇÕES INTERCOMPANY\<cod1>-<emp1>` | Move direto (sobrescreve mesmo nome); sem subpastas |
| **Atualizar caixa** | `app.py` → `atualizar_caixa_de_entrada` | Outlook COM | — | — | Apenas executa `SendAndReceive(False)` (timeout 5 min) |

### 4.3. Padrões de nomenclatura críticos
- **Conciliações:** `codigo1_x_codigo2_empresa1_x_empresa2_mm_yyyy.<ext>` (ex.: `0185_x_0024_TBRA_x_TID_10_2026.xlsm` → pasta `0185-TBRA`; aceita `_V<n>` opcional).
- **Navigator:** prefixo `(ANS|VOL(UME)?) SF (-|_| ) <3 dígitos>` + competência `mm_yyyy` no nome (cobre `ANS SF - 005/006/007`, `Volume SF - 007`, `Volume SF_014` e `Volume SF_014 ... Resumo`, inclusive timestamps do portal).
- **Quadro Resumo:** mapa fixo `CODIGOS_EMPRESA` com 10 empresas (`TBRA`, `TIS`, `TERRA`, `TGLOG`, `POP`, `RECICLA V`, `CLOUD`, `FIBRASIL`, `VSS`, `VSCD`). Novas empresas precisam ser incluídas nesse dicionário.

### 4.4. Build do executável (`gerar-executavel.ps1`) — Ponto de Atenção!
Para gerar um build limpo em uma máquina **Windows 10/11 (64 bits)**:
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-app.txt -r requirements-build.txt
# Execute o app uma vez para baixar o cliente desktop do Flet em %USERPROFILE%\.flet\client\
.\.venv\Scripts\python.exe app.py
# Gere o executável e o ZIP em dist-homologacao/
.\gerar-executavel.ps1
```

> **Ponto de atenção técnico (herança de build em Linux):** os executáveis atuais em `dist-homologacao/` foram atualizados via repacotamento do CArchive PyInstaller (o stub compilado originalmente em Windows Python 3.14 carrega `app_automacao_flet_v20.py` como módulo `"eliminacao_patrimonial"`). É por isso que `app.py` termina com:
> ```python
> if __name__ in ("__main__", "eliminacao_patrimonial"):
>     ft.run(main)
>     if __name__ == "eliminacao_patrimonial":
>         sys.exit(0)
> ```
> Ao rodar `.\gerar-executavel.ps1` em uma máquina Windows, o PyInstaller recompila tudo do zero nativamente e esse *shim* deixa de ser necessário.

---

## 5. Arquitetura e Regras — Painel Databricks (`databricks_painel/`)

### 5.1. Abas e regras de negócio implementadas
1. **Eliminação Patrimonial (Item 7):**
   - Base atual: `Painel Eliminação Patrimonial_08-2026.xlsx` (29 cruzamentos, aba `Sum` por analista e `Temas Principais`).
   - Fórmulas: `H = Ativo(1) + Passivo(4)`, `I = Passivo(2) + Ativo(3)`, `J = H + I`, `Var. Horiz. = (J / K) - 1`.
   - Filtros: **Data / Período (`st.date_input`)**, Responsável, Status Analista/Revisor, Movimentação, Ordenação e Busca textual.
2. **Eliminação de Resultado (Item 8):**
   - Base atual: `Painel Eliminacao_Resultado_10-2026.xlsx` (**29 cruzamentos reais**, 12 meses `Jan`–`Dez` + aba `Todos Cruzamentos` com 66 cruzamentos).
   - Fórmulas oficiais da aba `Resumo`:
     - `Inef. Líq.` mensal = `Inef. Trib + Diferença`
     - **Coluna `AR` (`acum_inef_trib_ar`):** soma das 12 colunas de `Inef. Trib`
     - **Coluna `AS` (`acum_diferenca_as`):** soma das 12 colunas de `Diferença`
     - **Coluna `AT` (`acum_inef_liq_at`):** soma das 12 colunas de `Inef. Líq.`
     - **Coluna `AU` (`sugestao_diferenca_au`):** `Receita Bruta maior que Despesa` (`AS > 0`), `Despesa maior que Receita Bruta` (`AS < 0`) ou `Sem Diferença` (`AS == 0`).
   - Sub-abas: *Resumo (Painel)* (modo *Mês Referência + Anterior* ou *Ano Completo Jan–Dez*), *Resumo por Analista*, *Histórico Mensal (Jan–Dez)* e *Todos Cruzamentos*.
3. **Composições Gerais e Elimináveis — Patrimonial (Item 9):**
   - Regras Silver para as 4 abas (`Eliminação x CompFinal`, `Expurgadas_CompFinal`, `Somente_CompFinal`, `Somente_Eliminacao`) e **Quadro Sintético** com status de liberação.

### 5.2. Cuidados ao editar `databricks_painel/`
- `app.py` não importa `excel_loader.py` em tempo de execução no Databricks Apps (é arquivo único autocontido com os dados iniciais embutidos). Ao atualizar planilhas-base, regenere `DADOS_INICIAIS_*` em `app.py`, copie para `app_databricks.py`, atualize `state_*.json` e `Notebook_Painel_Intercompany_Cloud.py`.
- Em `excel_loader.py`, `_parse_float` trata strings contábeis brasileiras (ex.: `' (0,85)'` → `-0.85`). Preserve a soma em ponto flutuante antes do arredondamento final em `recalcular_linha_resultado_anual` para evitar divergências de centavos em relação ao Excel.

---

## 6. Setup do Ambiente, Execução e Testes

### 6.1. Rodar a suíte completa de testes (Linux ou Windows)
```bash
python3 -m unittest discover -s tests -v
```
Resultado esperado: **35 testes aprovados** (sem necessidade de Outlook, rede corporativa ou Databricks).

### 6.2. Verificação de sintaxe rápida
```bash
python3 -m py_compile app.py attachment_archive.py company_folder.py outlook_sync.py \
  eliminacao-patrimonial.py eliminacao-resultado.py composicao-geral.py \
  quadro-resumo-patrimonial.py conciliacao-intercompany.py acessar-validator.py \
  databricks_painel/app.py databricks_painel/excel_loader.py databricks_painel/pipeline_silver_gold.py
```

### 6.3. Rodar o painel Streamlit localmente
```bash
python3 -m venv .venv-painel
source .venv-painel/bin/activate  # ou .venv-painel\Scripts\activate no Windows
pip install -r databricks_painel/requirements.txt
streamlit run databricks_painel/app.py
```

### 6.4. Convenções do código
- **Scripts desktop (raiz) e `tests/` (exceto `test_databricks_painel.py`):** indentação com **tabs** (`\t`).
- **`databricks_painel/` e `tests/test_databricks_painel.py`:** indentação com **4 espaços**.
- **Idioma:** código, docstrings, mensagens de log e interface em **português (PT-BR)**.

---

## 7. Pendências e Próximos Passos (Backlog Técnico)

| Prioridade | Item | Contexto / Próximo passo sugerido |
| :---: | :--- | :--- |
| **Alta** | **Job & Pipeline Databricks para Upload de Arquivos** | Hoje `databricks_painel/app.py` trabalha em memória (`st.session_state`). Falta adicionar upload via `st.file_uploader` gravando no Unity Catalog Volume (`/Volumes/<catalog>/silver/arquivos_intercompany/inbox/`), criar DAB (`databricks.yml` + Lakeflow Job Serverless com `File Arrival Trigger` + Spark Declarative Pipeline Bronze→Silver→Gold) e conectar o App ao SQL Warehouse (`MERGE INTO` preservando status/comentários manuais). |
| **Média** | **Atualizar Painel Patrimonial para competência atual** | A aba Patrimonial ainda usa `Painel Eliminação Patrimonial_08-2026.xlsx`; atualizar assim que o arquivo de `10/2026`+ for disponibilizado. |
| **Média** | **Validar extensão `.xlsb` no Navigator** | O print do SharePoint na documentação mostra `Volume SF - 007` em `.xlsb`, mas `acessar-validator.py` aceita hoje apenas `{".xls", ".xlsx", ".csv", ".xlsm", ".zip"}` conforme pedido. Confirmar com o time de negócio se `.xlsb` deve ser liberado. |
| **Média** | **Build limpo em Windows** | Executar `.\gerar-executavel.ps1` em máquina Windows para gerar `.exe` nativo limpo em `dist-homologacao/`. |
| **Baixa** | **Higienização do repositório** | Remover ou arquivar branches já mergeadas (`conciliacao`, `navigator`, `quadro-resumo`, `fase2-*`), avaliar remoção de `build-homologacao/` do versionamento Git (artefatos grandes) e revisar arquivos legados (`interno.py`, `executar-rpa.ps1`, `config/*.json`). |

---

## 8. Checklist de Onboarding (Primeira Semana)

- [ ] Obter acesso à VPN corporativa e permissão de leitura/escrita em `\\brtssisp003\bbb0133$\2 - Intercompany`.
- [ ] Confirmar acesso ao workspace Databricks (`https://dbc-50a1800d-e3b0.cloud.databricks.com/` ou workspace corporativo atual) com João Eduardo Furtado Fragoso.
- [ ] Clonar o repositório na branch `main` e executar `python3 -m unittest discover -s tests -v` (35/35 OK).
- [ ] Ler o [Guia do Usuário (Getting Started)](guia-usuario-getting-started.md) para entender o fluxo operacional de ponta a ponta.
- [ ] Alinhar com o time de negócio (Beatriz / Mayara / Thais / Cibele) o formato exato dos arquivos que serão enviados no futuro Upload do Databricks (painéis consolidados vs relatórios individuais da Accenture) antes de estruturar o DAB de Job & Pipeline.

