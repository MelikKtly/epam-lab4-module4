# MCP Workshop - Lab Project

Bu proje, **Model Context Protocol (MCP) Workshop** kapsamında oluşturulmuştur.

## Proje Yapısı

```
epam-lab4-module4/
├── .vscode/
│   └── mcp.json                    # Workspace MCP konfigürasyonu
├── .github/
│   └── prompts/                    # Tekrar kullanılabilir prompt workflow'ları
│       ├── sync-to-jira.prompt.md
│       ├── sync-to-confluence.prompt.md
│       ├── check-sync-status.prompt.md
│       └── sync-plan.prompt.md
├── specs/
│   ├── stories/                    # Jira user story'leri (markdown)
│   │   └── STORY-001.md
│   ├── epics/                      # Jira epic'leri (markdown)
│   │   └── EPIC-001.md
│   └── prds/                       # Product Requirements Docs
│       └── PRD-001.md
└── README.md
```

## MCP Sunucuları

| Sunucu | Amaç | Kullanılan Lablar |
|--------|------|-------------------|
| **Context7** | Güncel kütüphane dokümantasyonu | Lab 1 |
| **Playwright** | Tarayıcı otomasyonu ve test | Lab 2 |
| **Atlassian** | Jira/Confluence entegrasyonu | Lab 3-4 |

## Kurulum

### 1. Context7 API Key Alın
- [https://context7.com/dashboard](https://context7.com/dashboard) adresine gidin
- API key oluşturun
- `.vscode/mcp.json` dosyasındaki `YOUR_CONTEXT7_API_KEY_HERE` değerini gerçek key ile değiştirin

### 2. Atlassian Sandbox Hesabı
- [https://www.atlassian.com/try/cloud/signup](https://www.atlassian.com/try/cloud/signup) adresinde sandbox hesabı oluşturun
- Jira projesi oluşturun (Proje anahtarı: `MCPW`)
- Confluence space'i oluşturun (Space key: `MCPDOCS`)

### 3. Playwright Browser Yükleyin
```bash
npx playwright install chromium
```

## Tekrar Kullanılabilir Prompt'lar

### Jira Sync
```
/sync-to-jira sync all my stories
```

### Confluence Sync
```
/sync-to-confluence sync all my PRDs
```

### Sync Durumu Kontrolü
```
/check-sync-status show me what's out of sync
```

### İki Yönlü Sync Planı
```
/sync-plan generate a two-way sync plan
```

## Lab Kılavuzları

Lab rehberlerine `OneDrive_1_5-12-2026/` klasöründen ulaşabilirsiniz:

1. [Lab 0: Pre-Lab Setup](OneDrive_1_5-12-2026/lab-00-pre-lab-setup.md)
2. [Lab 1: Context7](OneDrive_1_5-12-2026/lab-01-context7.md)
3. [Lab 2: Playwright](OneDrive_1_5-12-2026/lab-02-playwright.md)
4. [Lab 3: Jira Sync](OneDrive_1_5-12-2026/lab-03-jira-sync.md)
5. [Lab 4: Confluence Sync](OneDrive_1_5-12-2026/lab-04-confluence-sync.md)
6. [Lab 5: Reusable Prompts](OneDrive_1_5-12-2026/lab-05-reusable-prompts.md)
