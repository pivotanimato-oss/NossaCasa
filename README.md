# Lista Casa — Will & Anna 🏠

App para gerenciar lista de compras, tarefas da casa e inventário.

## Features

### 📋 Aba Compras
- **Lado A**: Ver o que falta em casa
- **Lado B**: Lista de compras para ir às compras
- Adicionar itens com quantidade e frequência (1× ou recorrente)
- Sincronização automática entre os dois lados
- Swipe para eliminar itens
- Pesquisa em tempo real
- Suporte para imagens de talões (análise com IA)

### 🏠 Aba Casa
- Lista de todos os itens por categoria
- Marcar itens como comprados
- Adicionar itens à lista de compras diretamente
- Filtrar por categoria
- Ordenar por preço

### ✅ Aba Afazeres
- Criar tarefas com datas limite
- Atribuir tarefas (Anna / Will)
- Prioridade e urgência
- Arrastar para reordenar

## Tech Stack

- **HTML5** — Markup semântico
- **CSS3** — Glassmorphism, animações fluidas
- **JavaScript Vanilla** — Sem frameworks
- **LocalStorage** — Persistência de dados
- **SheetJS** — Importar/exportar Excel
- **Web Manifest** — PWA instalável

## Como Usar

### Localmente
1. Clone o repositório
2. Abra `index.html` no navegador
3. Ou hospede em qualquer servidor estático

### Como PWA
1. Abra em dispositivo móvel ou desktop
2. Clique em "Instalar" (ícone de adicionar à tela inicial)
3. A app funciona offline com sincronização automática

## Estrutura

```
lista-casa/
├── index.html          # Ficheiro principal (tudo-em-um)
├── manifest.json       # Configuração PWA
├── .gitignore         # Ficheiros a ignorar no Git
├── README.md          # Este ficheiro
└── icons/
    ├── icon-192.png   # Ícone pequeno
    └── icon-512.png   # Ícone grande
```

## Armazenamento

Os dados são guardados localmente no dispositivo:
- `will_anna_house_data` — Lista principal da casa
- `will_anna_shoplist` — Lista de compras
- `will_anna_mirror` — Itens espelhados
- `will_anna_todo` — Tarefas

## Responsividade

- 📱 Mobile (até 600px) — Otimizado para touch
- 💻 Desktop (600px+) — Ecrã completa com sidebar

## Sobre

App desenvolvida para Will & Anna para organizar a casa e compras.

---

**Última atualização:** Maio 2026
