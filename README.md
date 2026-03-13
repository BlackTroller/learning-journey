# 🧠 Learning Journey

This repository contains my personal notes made in [Obsidian](https://obsidian.md).

## 🚀 What's Here
- **Progress Logs:** Daily/weekly progress on different projects.
- **Concepts & Learnings:** Technical knowledge and new skills acquired.
- **Cheat Sheets:** Quick reference guides and command lists.
- **Setup Guides:** Environment configurations (Arch Linux, Dev Tools).

## 📂 Structure
```
.
├── _meta/               # Settings, configs backup, and templates
│   └── configs/         # Obsidian settings backup (themes, plugins)
├── setup/               # Installation and environment guides
├── cheat-sheets/        # Quick commands and reference lists
├── notes/               # Personal notes organized by topics
│   ├── development/     # Programming, tools, and tech
│   ├── projects/        # Specific project logs
│   └── reflections/     # Personal summaries and insights
└── README.md
```

🛠️ How to Restore my Setup

If you are cloning this repository to a new machine, follow these steps to restore all themes, plugins, and hotkeys:

1. **Open Obsidian** and select this folder (`Notes`) as your Vault.
2. **Close Obsidian** (important to avoid file conflicts).
3. **Run the restore command** in your terminal inside the `Notes` folder:

```bash
cp -r _meta/configs/{appearance.json,hotkeys.json,core-plugins.json,community-plugins.json,plugins,themes,snippets} .obsidian/ 2>/dev/null && echo "Setup restored! Restart Obsidian."
```

Use o código com cuidado.

4. **Reopen Obsidian** and everything will be ready!

---

🧠 Anotações de Progresso e Aprendizado

Este repositório contém as minhas anotações pessoais feitas em Obsidian.

🚀 O que encontras aqui

- **Registos de Progresso:** Notas sobre o meu progresso em diferentes projetos.
- **Conceitos e Aprendizagens:** Novos conhecimentos e competências adquiridas.
- **Cheat Sheets:** Guias de consulta rápida e listas de comandos.
- **Guias de Setup:** Configurações de ambiente e instalações (Arch Linux, Dev Tools).

📂 Estrutura

```
.
├── _meta/               # Configurações, backup de configs e templates
│   └── configs/         # Backup das definições do Obsidian (temas, plugins)
├── setup/               # Tutoriais de instalação e configuração
├── cheat-sheets/        # Comandos rápidos e listas de referência
├── notas/               # Notas pessoais organizadas por temas
│   ├── desenvolvimento/ # Programação, ferramentas e tecnologia
│   ├── projetos/        # Diários de projetos específicos
│   └── reflexoes/       # Resumos e reflexões pessoais
└── README.md
```

Use o código com cuidado.

🛠️ Como Restaurar o meu Setup

Se estiveres a clonar este repositório num novo PC, segue estes passos para restaurar todos os temas, plugins e atalhos:

1. **Abre o Obsidian** e seleciona esta pasta (`Notes`) como o teu Cofre (Vault).
2. **Fecha o Obsidian** (importante para evitar conflitos de ficheiros).
3. **Executa o comando de restauro** no teu terminal dentro da pasta `Notes`:

```bash
cp -r _meta/configs/{appearance.json,hotkeys.json,core-plugins.json,community-plugins.json,plugins,themes,snippets} .obsidian/ 2>/dev/null && echo "Setup restaurado! Reinicia o Obsidian."
```

Use o código com cuidado.

4. **Reabre o Obsidian** e tudo estará configurado!

Recursos

- Obsidian - Aplicação de notas em Markdown
- Documentação oficial