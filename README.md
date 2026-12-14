### Oi, eu sou o Guilherme 👋

Trabalho com dados: Power BI, SQL e Python. Se um relatório dá trabalho manual toda semana, eu provavelmente estou tentando automatizar, quase sempre com o Claude Code do lado.

```python
guilherme = {
    "trabalho": "dados de estoque e vendas em Planejamento Comercial",
    "stack": ["Power BI", "DAX", "Power Query", "SQL", "BigQuery", "Python", "Excel"],
    "dia_a_dia": ["Claude Code", "Git", "Obsidian", "Figma"],
    "formacao": ["MBA em Business Intelligence", "Engenharia da Computação"],
    "projeto_paralelo": "TremaHub",
    "maior_ganho_recente": "processo de ~1 dia rodando em ~2 horas com Python",
}
```

#### 🤖 O que tenho construído com o Claude Code

A maioria é de trabalho e fica em repositório privado (🔒), então aqui vai só o que cada um faz.

| Projeto | O que faz | Stack |
|---|---|---|
| 🔒 Dashboards como código | Power BI em PBIP: modelo e telas versionados no Git, consultas BigQuery dentro do modelo, layout desenhado antes no Figma e fundos das telas gerados por script. Hoje são três: indicador de estoque por família de veículo, aging histórico e fila de veículos a receber | Power BI, TMDL, DAX, SQL, Python |
| 🔒 Motor e validação de indicador | Scripts que reconstroem o histórico semanal de um indicador a partir das mesmas consultas do Power BI, e um projeto separado que confere o resultado contra a planilha oficial | Python, BigQuery |
| 🔒 Relatórios automáticos por e-mail | Lê o BigQuery, gera PDF e Excel, põe a imagem do relatório no corpo do e-mail e deixa os rascunhos prontos no Outlook, um geral e um por regional, já conferidos antes do envio | Python, SQL, Outlook |
| 🔒 Dashboard HTML de arquivo único | Resumo semanal de vendas e estoque gerado do data lake, que abre com duplo clique, sem servidor | Python, HTML, BigQuery |
| 🔒 App desktop de automação | Automatiza tarefas repetitivas num sistema web (cadastros, importação de planilhas, conferências), com instalador que não pede administrador e versões publicadas no GitHub | Python, PowerShell |
| 🔒 Vaults como memória para IA | Um vault do Obsidian por área (trabalho, pessoal e empresa) que os agentes leem antes de trabalhar, com regras, decisões e pendências marcadas como confirmado ou inferido, e um verificador de links e estrutura | Obsidian, Markdown, Python |
| 🔒 Painel dos meus agentes | App local num único .exe que mostra, ao vivo, o grafo de agentes, hubs e servidores MCP, com alertas e uma sala em pixel art onde cada agente anda até a ferramenta que está usando | Node.js, Cytoscape |
| [controle-financeiro](https://github.com/Guilherme1ss/controle-financeiro) | PWA para cartões, faturas, parcelas e metas, que funciona offline · [abrir](https://guilherme1ss.github.io/controle-financeiro/) | JavaScript |

#### 🧠 Como eu trabalho com IA

- Toda mudança vira commit, em branch e pull request, para ficar rastreável
- Cada projeto tem README, regras, manutenção e pendências, atualizados junto com o código
- O vault é a fonte da verdade: o agente lê antes de começar e grava o que aprendeu no fim
- Consultas ao data lake só de leitura, e todo número rastreável até o registro de origem

#### 📌 Outros projetos públicos

| Projeto | O que é | Stack |
|---|---|---|
| [Bot_Probabilidade_ECV](https://github.com/Guilherme1ss/Bot_Probabilidade_ECV) | Bot que coleta probabilidades do EC Vitória por scraping e posta duas vezes por dia | Python |
| [Coluna_txt](https://github.com/Guilherme1ss/Coluna_txt) | Converte colunas de Excel ou texto colado em TXT, já limpo e normalizado | Python, Streamlit |
| [agendae](https://github.com/Guilherme1ss/agendae) | App de agendamentos com login, painel e reservas | Next.js, TypeScript |

#### 🛠️ Ferramentas

<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white" alt="BigQuery">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white" alt="Obsidian">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Figma">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

<p>
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=Guilherme1ss&show_icons=true&include_all_commits=true&count_private=true&theme=dark&hide_border=true" alt="Estatísticas do GitHub">
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Guilherme1ss&layout=compact&langs_count=6&theme=dark&hide_border=true" alt="Linguagens mais usadas">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Guilherme1ss/Guilherme1ss/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Guilherme1ss/Guilherme1ss/output/github-contribution-grid-snake.svg">
  <img alt="Animação da cobrinha comendo as contribuições" src="https://raw.githubusercontent.com/Guilherme1ss/Guilherme1ss/output/github-contribution-grid-snake.svg">
</picture>

📫 [LinkedIn](https://br.linkedin.com/in/guilherme-ferreira-0a38aa113) · [e-mail](mailto:guilherme.ferreira1ss@gmail.com) · portfólio em breve
