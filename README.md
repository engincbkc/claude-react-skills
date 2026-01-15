# Claude React Skills

Claude Code için React + Vite + TanStack + Zustand best practices skills koleksiyonu.

Vercel Engineering'in [agent-skills](https://github.com/vercel-labs/agent-skills) projesinden ilham alınarak oluşturulmuştur.

## Skills İçeriği

| Skill | Kural Sayısı | Açıklama |
|-------|--------------|----------|
| `react-vite-best-practices` | 20+ | Bundle optimization, rendering, state patterns |
| `tanstack-patterns` | 15+ | Router & Query best practices |
| `zustand-patterns` | 10+ | Store design, selectors, middleware |
| `component-conventions` | 15+ | Radix UI, Tailwind, forms, a11y |

## Yapı

Her skill modüler yapıda organize edilmiştir:

```
skills/
├── react-vite-best-practices/
│   ├── SKILL.md                    # Özet ve hızlı başvuru
│   └── references/
│       └── rules/
│           ├── _sections.md        # Kategori organizasyonu
│           ├── _template.md        # Yeni kural şablonu
│           ├── bundle-dynamic-imports.md
│           ├── bundle-barrel-files.md
│           ├── render-memoization.md
│           └── ...
├── tanstack-patterns/
│   ├── SKILL.md
│   └── references/
│       ├── router-file-structure.md
│       ├── router-navigation.md
│       ├── query-keys.md
│       └── ...
├── zustand-patterns/
│   ├── SKILL.md
│   └── references/
│       ├── store-basics.md
│       ├── store-selectors.md
│       └── ...
└── component-conventions/
    ├── SKILL.md
    └── references/
        ├── component-structure.md
        ├── tailwind-cn.md
        └── ...
```

## Kurulum

### Hızlı Kurulum (Global)

```bash
git clone https://github.com/engincbkc/claude-react-skills.git
mkdir -p ~/.claude/skills
cp -r claude-react-skills/skills/* ~/.claude/skills/
```

### Tek Satırda

```bash
git clone https://github.com/engincbkc/claude-react-skills.git /tmp/cs && cp -r /tmp/cs/skills/* ~/.claude/skills/ && rm -rf /tmp/cs
```

### Proje Bazlı (Takımla Paylaşım)

```bash
# Projenizin root dizininde
mkdir -p .claude
cp -r /path/to/claude-react-skills/skills .claude/skills
```

### Symlink (Güncellemeler için)

```bash
git clone https://github.com/engincbkc/claude-react-skills.git ~/.claude-react-skills
ln -s ~/.claude-react-skills/skills ~/.claude/skills
```

## Kullanım

Skills otomatik olarak ilgili bağlamlarda aktif olur:

| Senaryo | Aktif Skill |
|---------|-------------|
| Component yazarken | `react-vite-best-practices` + `component-conventions` |
| Route tanımlarken | `tanstack-patterns` |
| Store oluştururken | `zustand-patterns` |
| Form eklerken | `component-conventions` |
| Query yazarken | `tanstack-patterns` |

### Manuel Tetikleme

```
"zustand-patterns skill'ini kullanarak bu store'u refactor et"
"react-vite-best-practices kurallarına göre bu component'i optimize et"
```

## Kural Formatı

Her kural dosyası standart bir format izler:

```markdown
# Kural Başlığı

**Kategori:** Bundle | Rendering | State | ...
**Etki:** CRITICAL | HIGH | MEDIUM | LOW
**Etiketler:** `tag1`, `tag2`

## Problem
[Neden bu kural önemli]

## Yanlış Kullanım
[Kod örneği]

## Doğru Kullanım
[Kod örneği]

## Ne Zaman Uygulanmalı
[Durumlar listesi]
```

## Yeni Kural Ekleme

1. İlgili skill'in `references/rules/` klasörüne git
2. `_template.md` dosyasını kopyala
3. Kuralı yaz
4. `_sections.md` dosyasına ekle

## Tech Stack Uyumluluğu

- React 19+
- Vite 6+
- TanStack Router
- TanStack Query (React Query)
- Zustand
- Tailwind CSS 4+
- Radix UI
- React Hook Form + Zod
- TypeScript

## Katkıda Bulunma

1. Fork yapın
2. Feature branch: `git checkout -b feature/new-rule`
3. Commit: `git commit -m "feat: add new rule"`
4. Push: `git push origin feature/new-rule`
5. Pull Request açın

## Lisans

MIT
