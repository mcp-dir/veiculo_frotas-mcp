# Veículos do Proprietário

### Veículos do Proprietário for Claude, ChatGPT and AI agents

Lists the vehicles linked to a CPF or CNPJ nationwide, from the document provided. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Veículos do Proprietário`, URL `https://api.mcp.ai/p_veiculo_frotas`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_frotas&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX2Zyb3RhcyJ9)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=veiculo_frotas&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_frotas%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_veiculo_frotas
```

---

## 1 tool

| Tool | Description |
|---|---|
| `veiculo_frotas_consultar` | Lista os veículos vinculados a um CPF ou CNPJ em âmbito nacional, a partir do documento informado. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_veiculo_frotas` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
