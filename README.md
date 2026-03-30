# 🔗 UTM Builder — Interno

Ferramenta interna para geração de links UTM padronizados, desenvolvida para garantir consistência na nomenclatura de campanhas e confiabilidade nos relatórios do GA4 e plataformas de BI.

> Acesse via GitHub Pages: `https://seu-usuario.github.io/utm-builder/utm-builder.html`

---

## O que é

O UTM Builder é uma aplicação web single-page (HTML + CSS + JS puro, sem dependências) que guia o time de marketing na criação de links rastreados com os parâmetros UTM corretos, seguindo a taxonomia oficial definida internamente.

---

## Funcionalidades

### 🔗 Builder
- Formulário com todos os parâmetros UTM suportados
- Preview do link gerado em tempo real com syntax highlighting
- Validação de URL em tempo real (aceita apenas `https://` ou `http://`)
- Alertas de combinação incoerente entre `utm_source` e `utm_medium`
- Checklist dos campos obrigatórios com feedback visual
- Chips de atalho para os sources mais usados
- Botão de copiar link com fallback para ambientes restritos

### 📋 Histórico
- Lista de links salvos durante a sessão
- Estatísticas: source mais usado, medium mais usado, links gerados hoje
- Ações de copiar e excluir por item

### 📚 Taxonomia
- Referência completa dos valores aceitos para cada parâmetro
- Padrões de nomenclatura para `utm_campaign` e `utm_content`
- Regras gerais de formatação (minúsculas, hífens, sem acentos)

### 🚀 Atualizações
- Changelog com histórico de todas as versões
- Filtros por categoria: Nova feature, Correção, Melhoria de UX
- Cards com descrição detalhada de cada mudança e chips dos componentes afetados

---

## Parâmetros suportados

| Parâmetro | Obrigatório | Descrição |
|---|---|---|
| `utm_source` | ✅ | Origem do tráfego |
| `utm_medium` | ✅ | Canal / tipo de mídia |
| `utm_campaign` | ✅ | Nome da campanha |
| `utm_content` | — | Variação / criativo |
| `utm_term` | — | Palavra-chave (search) |
| `utm_id` | — | Identificador único da campanha |
| `utm_source_platform` | — | Plataforma de veiculação (GA4) |

---

## Taxonomia oficial

### `utm_source`

| Valor | Uso |
|---|---|
| `google` | Google Ads / Busca orgânica |
| `meta` | Meta Ads — campanhas **pagas** |
| `instagram` | Instagram — posts **orgânicos** |
| `facebook` | Facebook — posts **orgânicos** |
| `threads` | Threads — posts **orgânicos** |
| `linkedin` | LinkedIn Ads / Orgânico |
| `tiktok` | TikTok Ads |
| `email` | Email Marketing |
| `whatsapp` | WhatsApp / Disparos |
| `influencer` | Influenciadores |
| `parceiro` | Parcerias / Co-marketing |
| `organico` | Tráfego orgânico genérico |

> ⚠️ Para campanhas pagas no Meta (Facebook/Instagram Ads), use `meta` como source. Para posts orgânicos, use `instagram`, `facebook` ou `threads`.

### `utm_medium`

| Valor | Uso |
|---|---|
| `cpc` | Custo por Clique |
| `cpm` | Custo por Mil Impressões |
| `display` | Banners / Display |
| `social` | Redes Sociais Pagas |
| `email` | Email |
| `push` | Push Notification |
| `sms` | SMS |
| `influencer` | Influenciador / Creator |
| `afiliado` | Afiliados |
| `organico` | Tráfego Orgânico |

### `utm_campaign` — padrão de nomenclatura

```
[nome]-[ano]-[fase]
```

Exemplo: `black-friday-2025-bottom`

| Segmento | Valores |
|---|---|
| `[nome]` | Nome descritivo da ação |
| `[ano]` | `2025`, `2026`… |
| `[fase]` | `top`, `mid`, `bottom` |

### `utm_content` — padrão de nomenclatura

```
[formato]-[posicao]-[versao]
```

Exemplo: `banner-topo-v2`

| Segmento | Valores |
|---|---|
| `[formato]` | `banner`, `video`, `stories`, `reel` |
| `[posicao]` | `topo`, `meio`, `rodape` |
| `[versao]` | `v1`, `v2`, `v3`… |

### `utm_source_platform`

| Valor | Plataforma |
|---|---|
| `google_ads` | Google Ads |
| `meta_ads` | Facebook / Instagram Ads |
| `linkedin_ads` | LinkedIn Ads |
| `tiktok_ads` | TikTok Ads |
| `dv360` | Display & Video 360 |
| `search_ads_360` | Search Ads 360 |
| `klaviyo` | Klaviyo (Email) |
| `rd_station` | RD Station |
| `manual` | Inserção manual / planilha |

---

## Regras gerais

- ✅ Tudo em **minúsculas**
- ✅ Palavras separadas por **hífen** (`-`)
- ✅ Sem espaços em nenhum campo
- ✅ Sem acentos ou caracteres especiais
- ❌ Não use: `Facebook`, `Instagram`, `Google Ads` (use os valores da taxonomia)

---

## Arquivos do repositório

| Arquivo | Descrição |
|---|---|
| `utm-builder.html` | Versão de trabalho — sempre atualizada |
| `utm-builder-beta-1.0.html` | Snapshot da Beta 1.0 — referência para rollback |
| `README.md` | Este arquivo |

---

## Versões

| Versão | Data | Destaques |
|---|---|---|
| `Beta 1.0` | Mar 2026 | Snapshot de referência para rollback |
| `v1.4` | Mar 2026 | Validação de URL, alertas de incoerência, correção meta+cpc, instagram/facebook/threads como sources |
| `v1.3` | Mar 2026 | Novos parâmetros: `utm_id` e `utm_source_platform` |
| `v1.2` | Mar 2026 | Correção do botão Copiar Link |
| `v1.1` | Mar 2026 | Histórico migrado para memória |
| `v1.0` | Mar 2026 | Lançamento inicial |

---

## Como usar localmente

Nenhuma instalação necessária. Basta abrir o arquivo no navegador:

```bash
open utm-builder.html
```

Ou fazer upload do arquivo em qualquer servidor estático — incluindo GitHub Pages.

---

## Como fazer rollback para a Beta 1.0

Se alguma atualização precisar ser revertida, basta substituir o conteúdo de `utm-builder.html` pelo conteúdo de `utm-builder-beta-1.0.html` e fazer um novo commit.
