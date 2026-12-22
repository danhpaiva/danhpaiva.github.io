<div align="center">

# danhpaiva.github.io

**Currículo web pessoal — Daniel Paiva**
Engenheiro de Software .NET | Sistemas Distribuídos | Cloud | Microserviços

[![Deploy](https://github.com/danhpaiva/danhpaiva.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/danhpaiva/danhpaiva.github.io/actions/workflows/deploy.yml)
[![Lighthouse CI](https://github.com/danhpaiva/danhpaiva.github.io/actions/workflows/lighthouse.yml/badge.svg)](https://github.com/danhpaiva/danhpaiva.github.io/actions/workflows/lighthouse.yml)
[![E2E Tests](https://github.com/danhpaiva/danhpaiva.github.io/actions/workflows/e2e.yml/badge.svg)](https://github.com/danhpaiva/danhpaiva.github.io/actions/workflows/e2e.yml)
[![Astro](https://img.shields.io/badge/Astro-7.x-BC52EE?logo=astro&logoColor=white)](https://astro.build)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-deployed-22863a?logo=github)](https://danhpaiva.github.io)
[![Node](https://img.shields.io/badge/Node.js-22.x-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![License](https://img.shields.io/badge/license-MIT-blue)](#license)

[🌐 Ver online](https://danhpaiva.github.io) · [💼 LinkedIn](https://linkedin.com/in/danhpaiva) · [💬 Telegram](https://t.me/danhpaiva)

</div>

---

## Sobre o projeto

Currículo web estático construído com **Astro 7**, layout **Bento Grid** responsivo e otimizado para SEO. O deploy é totalmente automatizado via **GitHub Actions** para o GitHub Pages a cada push nas branches `main` e `develop`.

### Funcionalidades

- **Hero animado** com efeito de digitação rotativa e fundo em grid
- **Seções completas**: Sobre, Experiência (timeline), Skills (barras animadas), Educação e Contato
- **Reveal on scroll** via Intersection Observer
- **Nav fixa** com efeito blur, menu mobile responsivo e scroll suave
- **SEO completo**: meta tags, Open Graph, Twitter Card e Schema.org `Person`
- **Zero frameworks CSS** — estilização com custom properties nativas
- **Performance**: output estático, fontes otimizadas, zero JS desnecessário

---

## Stack

| Tecnologia                                    | Uso                                         |
| --------------------------------------------- | ------------------------------------------- |
| [Astro 7](https://astro.build)                | Framework — output 100% estático            |
| CSS Custom Properties                         | Estilização sem frameworks                  |
| Google Fonts (Inter + JetBrains Mono)         | Tipografia                                  |
| GitHub Actions                                | CI/CD + Lighthouse CI automatizados         |
| GitHub Pages                                  | Hospedagem                                  |
| `@astrojs/sitemap`                            | Sitemap gerado automaticamente              |
| Lighthouse CI (`treosh/lighthouse-ci-action`) | Auditoria de performance e acessibilidade   |
| Playwright                                    | Testes E2E — navegação, seções, links e SEO |

---

## Começando

### Pré-requisitos

- Node.js 22+
- npm 10+

### Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/danhpaiva/danhpaiva.github.io.git
cd danhpaiva.github.io

# 2. Instale as dependências
npm install

# 3. Inicie o servidor de desenvolvimento
npm run dev
# → http://localhost:4321
```

### Scripts disponíveis

| Comando                   | Descrição                                |
| ------------------------- | ---------------------------------------- |
| `npm run dev`             | Servidor local com hot-reload            |
| `npm run build`           | Gera o build estático em `dist/`         |
| `npm run preview`         | Prévia local do build gerado             |
| `npm run test:e2e`        | Roda os testes E2E (requer build antes)  |
| `npm run test:e2e:ui`     | Abre o Playwright UI para debug visual   |
| `npm run test:e2e:report` | Abre o relatório HTML da última execução |

---

## Manutenção e atualização de dependências

Fluxo utilizado para subir o Astro (ex.: `v7.5.3`) dentro das faixas do `package.json`, auditar avisos transitórios e validar o build antes do commit:

```bash
# 1. Atualiza pacotes dentro das faixas permitidas no package.json
npm update

# 2. Confere o servidor local e a versão ativa do Astro
npm run dev

# 3. Inspeciona vulnerabilidades e checa se há patches mais novos para Astro/SVGO
npm audit
npm outdated astro svgo

# 4. Valida tipos/diagnósticos nos arquivos Astro (instala @astrojs/check/typescript se necessário)
npx astro check

# 5. Gera o build estático final em dist/ (páginas + assets + sitemap)
npm run build
```

> **Nota sobre `npm audit`:** advisories transitórios na cadeia `astro → svgo → css-select → css-what/domutils` afetam apenas o tempo de build/otimização (não vão para o bundle final do GitHub Pages). Evite `npm audit fix --force` se ele sugerir downgrade de versão major do Astro.

```bash
# 6. Revise o diff e commite apenas após check e build verdes
git status
git diff package.json
git add package.json package-lock.json
git commit -m "chore: update dependencies and verify astro build"
```

---

## Estrutura do projeto

```
danhpaiva.github.io/
├── .github/
│   └── workflows/
│       ├── deploy.yml          # CI/CD — build + deploy no GitHub Pages
│       └── lighthouse.yml      # Lighthouse CI — auditoria de qualidade
├── public/
│   ├── favicon.svg
│   └── photo.jpg               # Foto de perfil
├── src/
│   ├── components/
│   │   ├── Nav.astro
│   │   ├── BentoGrid.astro      # Composição das seções em grid (conteúdo vem de src/data/)
│   │   └── Footer.astro
│   ├── data/                    # Conteúdo do currículo (edite aqui: vagas, skills, formação, etc.)
│   │   ├── about.ts
│   │   ├── experience.ts
│   │   ├── skills.ts
│   │   ├── education.ts
│   │   ├── contact.ts
│   │   ├── nav.ts
│   │   └── types.ts
│   ├── layouts/
│   │   └── Layout.astro        # Layout base com SEO
│   ├── pages/
│   │   └── index.astro         # Página principal
│   └── styles/
│       └── global.css          # Design system (variáveis, utilitários)
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

---

## Deploy

O deploy é automático via GitHub Actions ao fazer push nas branches `main` ou `develop`.

**Configuração inicial (apenas uma vez):**

1. Acesse **Settings → Pages** no repositório
2. Em *Source*, selecione **GitHub Actions**
3. Faça push — o workflow cuida do build e publicação

O site ficará disponível em `https://danhpaiva.github.io` em aproximadamente 1 minuto.

---

## Foto de perfil

Substitua `public/photo.jpg` pela sua foto. Caso o arquivo não exista, o Hero exibe as iniciais **DP** automaticamente.

---

## License

Distribuído sob a licença [MIT](LICENSE).