# Claude React Skills

Claude Code için React + Vite + TanStack + Zustand best practices skills koleksiyonu.

## Skills İçeriği

| Skill | Açıklama |
|-------|----------|
| `react-vite-best-practices` | React 19 + Vite performance optimizasyonları |
| `tanstack-patterns` | TanStack Router & Query kullanım kalıpları |
| `zustand-patterns` | Zustand state management best practices |
| `component-conventions` | Component yazım kuralları, Radix UI + Tailwind patterns |

## Kurulum

### Yöntem 1: Proje bazlı (Takımla paylaşım için)

```bash
# Projenizin root dizininde
git clone https://github.com/[username]/claude-react-skills.git .claude-skills-temp
cp -r .claude-skills-temp/skills .claude/skills
rm -rf .claude-skills-temp
```

### Yöntem 2: Global kurulum (Tüm projeleriniz için)

```bash
# Home dizininde
git clone https://github.com/[username]/claude-react-skills.git ~/.claude-react-skills
cp -r ~/.claude-react-skills/skills/* ~/.claude/skills/
```

### Yöntem 3: Git submodule (Güncellemeler için)

```bash
# Projenizin root dizininde
git submodule add https://github.com/[username]/claude-react-skills.git .claude/skills-repo
ln -s .claude/skills-repo/skills .claude/skills
```

## Kullanım

Skills otomatik olarak ilgili bağlamlarda aktif olur:

- React component yazarken → `react-vite-best-practices` + `component-conventions`
- Route tanımlarken → `tanstack-patterns`
- State yönetimi yaparken → `zustand-patterns`
- Form oluştururken → `component-conventions`

### Manuel Tetikleme

Claude'a direkt olarak skill'i kullanmasını söyleyebilirsiniz:

```
"zustand-patterns skill'ini kullanarak bu store'u refactor et"
"tanstack-patterns'a göre bu query'yi düzelt"
```

## Dizin Yapısı

```
claude-react-skills/
├── README.md
├── skills/
│   ├── react-vite-best-practices/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── rules/
│   ├── tanstack-patterns/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── zustand-patterns/
│   │   ├── SKILL.md
│   │   └── references/
│   └── component-conventions/
│       ├── SKILL.md
│       └── references/
```

## Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/new-rule`)
3. Değişikliklerinizi commit edin
4. Push edin (`git push origin feature/new-rule`)
5. Pull Request açın

## Tech Stack Uyumluluğu

Bu skills aşağıdaki tech stack için optimize edilmiştir:

- React 19+
- Vite 6+
- TanStack Router
- TanStack Query (React Query)
- Zustand
- Tailwind CSS 4+
- Radix UI
- React Hook Form + Zod
- TypeScript

## Lisans

MIT
