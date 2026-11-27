[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Português**

# Pesquisa jurídica oficial para o seu assistente de IA — Portugal (`pt-legal-mcp`)

Este servidor Model Context Protocol (MCP) gratuito em modo de leitura liga o seu assistente de IA (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) ao Diário da República (`diariodarepublica.pt`) e às bases de dados da DGSI (`dgsi.pt`) para **Portugal**.

**Gratuito & Open Source (MIT) · Apenas leitura em portais oficiais · Sem chaves API · Nunca acede a ficheiros pessoais · Desinstalação em 1 clique**

---

## Instalação fácil (Sem programação, sem ZIP)

> [!TIP]
> **Instalador de 1 ficheiro (Sem extrair ZIP):** Transfira apenas o ficheiro abaixo e faça duplo clique — descarrega automaticamente todos os ficheiros necessários do GitHub em segundo plano e abre o assistente visual. O ZIP completo (`<> Code` → `Download ZIP`) continua disponível como opção.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/pt-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/pt-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Precisa de vários países? Utilize o **[Instalador Unificado Multi-País (jurisatlas/cli)](https://github.com/jurisatlas/cli)** ou o **[servidor unificado (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Transferir 1 ficheiro:** Clique na ligação Windows (`.bat`) ou macOS (`.command`) acima (ou no ZIP completo opcional).
2. **Duplo clique para iniciar:** O lançador transfere automaticamente os ficheiros atualizados do GitHub em segundo plano e abre o assistente gráfico.
3. **Ligar aplicações de IA:** Confirme as aplicações detetadas automaticamente (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), clique em **Install to Selected AI Clients** e reinicie a aplicação de IA.

**Nota para ChatGPT Desktop / Web & Claude Web:** Estas aplicações utilizam um URL HTTPS MCP remoto (`--transport streamable-http`, ver abaixo).

### Como ligar por ligação MCP ou JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `pt-legal-mcp` via `https://github.com/jurisatlas/pt-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `pt-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Vê um aviso do Windows SmartScreen ou macOS Gatekeeper? (Normal e seguro)</b></summary>

- **Windows (SmartScreen):** Clique em **Mais informações** → **Executar mesmo assim**.
- **macOS (Gatekeeper / Sequoia):** Abra **Definições do Sistema → Privacidade e segurança** e clique em **Abrir mesmo assim**.

</details>

**Segurança e desinstalação em 1 clique:** Funciona exclusivamente em modo de leitura em portais oficiais públicos e não acede aos seus documentos pessoais. Para remover tudo, abra novamente o instalador e clique em **Uninstall / Remove**.

---

## Experimente já: 3 exemplos de prompts

1. > Verifica a citação `ECLI:PT:STJ:2024:123.22.0T8LSB.L1.S1 or Diário da República` nos registos oficiais de Portugal, indica se foi confirmada oficialmente e resume a norma ou decisão.
2. > Pesquisa legislação em vigor e jurisprudência relevante em Portugal sobre uma questão jurídica concreta com ligações oficiais.
3. > Apresenta a hierarquia judicial de 3 instâncias em Portugal e encontra acórdãos recentes dos Tribunais da Relação.

---

## Hierarquia dos tribunais e fontes oficiais

| Instância | Tribunais abrangidos |
|:---|:---|
| **1.ª Instância (Tribunais de Comarca e TAF)** | 23 Tribunais Judiciais de Comarca & Tribunais Administrativos e Fiscais de Círculo (TAF) |
| **2.ª Instância (Tribunais da Relação e TCA)** | 5 Tribunais da Relação (Lisboa, Porto, Coimbra, Évora, Guimarães) & 2 Tribunais Centrais Administrativos (TCA Sul & TCA Norte) |
| **STJ, STA e Tribunal Constitucional** | Supremo Tribunal de Justiça (STJ), Supremo Tribunal Administrativo (STA) & Tribunal Constitucional (TC) |

- **Diário da República Eletrónico (diariodarepublica.pt):** [https://diariodarepublica.pt](https://diariodarepublica.pt) (`diariodarepublica.pt`, `pgdlisboa.pt`, `parlamento.pt`)
- **DGSI Bases Jurídico-Documentais (dgsi.pt — STJ, STA, 5 Tribunais da Relação & 2 TCA):** [http://www.dgsi.pt](http://www.dgsi.pt) (`dgsi.pt`, `stj.pt`, `tribunalconstitucional.pt`, `stadministrativo.pt`)

---

<details>
<summary><b>Referência técnica para programadores (6 ferramentas MCP, 3 prompts, uvx, JSON manual e Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Portugal. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Portugal, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Courts of Appeal (Tribunais da Relação & TCA), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Portugal. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Portugal citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/pt-legal-mcp/archive/refs/heads/main.zip pt-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/pt-legal-mcp/archive/refs/heads/main.zip pt-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "pt-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/pt-legal-mcp/archive/refs/heads/main.zip",
        "pt-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "pt-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/pt-legal-mcp/archive/refs/heads/main.zip",
        "pt-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Não constitui aconselhamento jurídico:** O JurisAtlas é uma ferramenta de apoio à investigação. Confirme sempre as fontes no Diário da República. Apenas `VERIFIED_OFFICIAL_RECORD` provém de uma API oficial. ([MIT License](../LICENSE))
