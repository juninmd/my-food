<div align="center">

# 🥗 WebDiet (Planejamento Alimentar)

<img src="docs/screenshots/home.png" alt="Tela Hoje do WebDiet com anéis de calorias e macros, contador de água, frase e refeições do dia" width="820" />

**Aplicativo moderno de planejamento alimentar e saúde feito com Flutter e Node.js.**<br/>
Plano diário de refeições, totais de calorias e macros e lista de compras, em inglês e português.

[![Flutter](https://img.shields.io/badge/Flutter-Latest-02569B?logo=flutter)](https://flutter.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?logo=nodedotjs)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.x-000000?logo=express)](https://expressjs.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<sub><a href="README.md">English</a> · **Português**</sub>

</div>

> Monte café da manhã, almoço e jantar em relação à meta diária de calorias, acompanhe os macros e transforme o plano em lista de compras. Comece com `flutter run`.

## 💡 Por que WebDiet

O WebDiet é um app de planejamento alimentar para pacientes e nutricionistas. A interface é clara (verde menta, sem bordas pesadas) e funciona como apoio ao planejamento, não como ferramenta clínica.

- **Uma tela para o dia**: refeições, calorias e progresso de proteínas, carboidratos e gorduras.
- **Local primeiro**: o catálogo de alimentos fica no dispositivo, sem conta obrigatória.
- **Bilíngue**: inglês e português, conforme o idioma do dispositivo.
- **Vivo, claro e escuro**: anéis de macros, copo de água e troca de refeições animados, seguindo o tema do sistema.

## 📸 Tour

Capturas feitas a partir do build web em execução.

| 🛒 Lista de compras | 🗂️ Catálogo de alimentos |
|---|---|
| ![Lista de compras agrupada por categoria](docs/screenshots/shopping-list.png) | ![Catálogo em grade com busca e filtros de macros](docs/screenshots/food-catalog.png) |

| 🧰 Ferramentas | ⚖️ Calculadora de IMC |
|---|---|
| ![Aba Ferramentas com IMC, receita aleatória, recomendação e catálogo](docs/screenshots/tools.png) | ![Calculadora de IMC com mostrador e sliders](docs/screenshots/bmi.png) |

## ✨ Funcionalidades

- **Plano diário**: opções de café da manhã, almoço e jantar com calorias, macros, ingredientes e descrição (`lib/data/meal_data.dart`).
- **Sugestão de calorias**: a ação "Me surpreenda" escolhe, entre as opções estáticas, a combinação mais próxima da meta diária (`lib/services/ai_recommendation_service.dart`). É baseada em regras, não em um serviço externo de IA.
- **Painel de nutrientes**: totais de calorias, proteínas, carboidratos e gorduras, além do contador de água.
- **Lista de compras**: agrupa os ingredientes do dia por categoria, marca itens comprados e copia a lista.
- **Catálogo de alimentos**: adicionar, editar e excluir alimentos com calorias e macros; anexar foto; buscar ignorando maiúsculas e acentos e filtrar por mais proteína, menos carboidrato ou leve (`lib/pages/food_catalog_page.dart`, `lib/pages/food_form_page.dart`, `lib/utils/food_filters.dart`).
- **Calculadora de IMC**: índice de massa corporal com categoria (`lib/utils/bmi_calculator.dart`).
- **Conteúdo aleatório**: frase motivacional e receita aleatória de APIs públicas sem chave.

## 🛠️ Como funciona

```mermaid
flowchart LR
  main["lib/main.dart"] --> home["lib/pages/home_page.dart"]
  home --> suggest["lib/services/ai_recommendation_service.dart"]
  home --> meals["lib/data/meal_data.dart"]
  home --> quotes["lib/services/api_service.dart"]
  quotes --> ext[("dummyjson.com, themealdb.com")]
  catalog["lib/pages/food_catalog_page.dart"] --> food["lib/services/food_service.dart"]
  food --> prefs[("shared_preferences, no dispositivo")]
  server["server.ts"] --> web[("build/web")]
```

- Não há banco de dados no backend. Alimentos e preferências ficam em `shared_preferences` no dispositivo.
- `server.ts` apenas serve o build web do Flutter (`build/web`), com fallback para `index.html` em rotas do cliente.
- A sugestão de calorias roda no cliente sobre as refeições estáticas, então funciona offline.
- As quatro abas ficam em `HomeShell` (`lib/widgets/home_shell.dart`): Hoje, Mercado, Catálogo e Ferramentas.

| Camada | Tecnologia |
|---|---|
| UI mobile e web | Flutter (Dart), estado com `StatefulWidget` e `setState` |
| Armazenamento local | `shared_preferences` |
| Servidor estático | Node.js 20+, Express 5, TypeScript (`tsx`) |
| CI/CD | GitHub Actions (`.github/workflows/`), GitHub Pages e semantic-release (`release.config.ts`) |

## 🚀 Começando

Requisitos: Flutter SDK (canal stable), Node.js 20+ e pnpm 10 (`packageManager` em `package.json`).

```bash
flutter pub get          # dependências Dart
flutter run              # roda o app em um dispositivo ou no navegador
```

Build web e servidor local:

```bash
pnpm install             # dependências Node (pnpm-lock.yaml)
flutter build web --release   # gera build/web (mesmo passo de build_web.sh)
pnpm start               # serve build/web com Express na PORT (padrão 8080)
```

O deploy web é feito pelo GitHub Pages; `build_web.sh` é apenas um auxiliar para builds locais.

## 🧭 Uso

Inicie o servidor estático depois de gerar o build web:

```bash
PORT=8089 pnpm start
```

```text
App listening on port 8089
```

Enquanto `build/web` não existir, requisições para `/` retornam 404.

## 🌐 Deploy

O app web é publicado no **GitHub Pages** pelo workflow [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml). Cada push na branch padrão (`master`) ou execução manual gera `build/web` e publica em:

```text
https://juninmd.github.io/my-food/
```

Configuração única para forks: em **Settings → Pages → Build and deployment**, selecione **Source: GitHub Actions**. Não é necessário Netlify, token ou `netlify.toml`.

O build usa `--base-href` do `actions/configure-pages`, então o app funciona no subcaminho `/my-food/`. Pull requests rodam o mesmo build sem publicar.

## ⚙️ Configuração

| Variável | Uso | Obrigatória / padrão | Exemplo |
|---|---|---|---|
| `PORT` | Porta HTTP do `pnpm start` (`server.ts`) | opcional, `8080` | `PORT=8089 pnpm start` |

## 🧑‍💻 Desenvolvimento

```sh
pnpm install              # dependências Node do pnpm-lock.yaml
pnpm start                # serve build/web em $PORT (padrão 8080)
pnpm run build            # compila server.ts com tsc (gera dist/); alias: build:server
pnpm run release          # semantic-release: tags e releases no GitHub (mantenedores)
flutter pub get           # dependências Dart
flutter gen-l10n          # regenera lib/l10n/generated a partir de app_en.arb e app_pt.arb
flutter analyze           # análise estática (flutter_lints)
flutter run               # roda o app em modo debug
flutter test              # testes unitários e de widget em test/
flutter build web --release   # build web de produção em build/web
```

## 🤝 Contribuindo

Siga o [CONTRIBUTING.md](CONTRIBUTING.md). Commits usam Conventional Commits, pois o semantic-release deriva versões deles.

Este projeto segue os padrões definidos em [AGENTS.md](AGENTS.md): regras de negócio fora de rotas e widgets, widgets reutilizáveis, tipagem estrita e meta de 150 linhas por arquivo.

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| 🇬🇧 <a href="README.md">README (en)</a> | Versão em inglês |
| 🔐 <a href="docs/security/security_audit.md">Auditoria de segurança</a> | revisão de segredos, dependências e configuração |
| 🗺️ <a href="ROADMAP.md">Roadmap</a> | visão de produto e trabalho planejado |

## 🔒 Segurança

- Nenhum segredo é versionado; `.gitignore` exclui `.env` e arquivos de chave. Detalhes em [docs/security/security_audit.md](docs/security/security_audit.md).
- O app chama duas APIs públicas sem chave: `dummyjson.com` (frases) e `themealdb.com` (receitas).
- O servidor estático só serve `build/web`; não possui endpoints de escrita.

## ⚠️ Limitações conhecidas

- Sem contas ou sincronização na nuvem. Alimentos e configurações ficam no dispositivo.
- Fotos de alimentos são redimensionadas ao escolher (máx. 1024 px, qualidade 80) e guardadas em base64 no `shared_preferences`; catálogos muito grandes ainda dividem a cota de preferências do navegador ou dispositivo.
- As opções de refeição são dados estáticos em `lib/data/meal_data.dart`; as nove entradas usam a mesma foto de exemplo (`assets/images/lanche.jpg`).
- A sugestão de calorias só escolhe entre as opções estáticas de refeição.
- Frases e receitas dependem de APIs de terceiros que podem ficar indisponíveis.
- Categorias de IMC são orientação geral e não substituem avaliação profissional.
- O build web precisa do Flutter SDK; `pnpm start` sozinho não serve nada até `build/web` existir.

## 🙏 Inspirações

| Projeto | O que aprendemos |
|---|---|
| [WebDiet](https://webdiet.com.br/site/HOME) | direção visual: verde menta limpo e bordas leves para pacientes e nutricionistas |

## 📄 Licença

MIT, conforme o badge acima. O repositório ainda não inclui um arquivo `LICENSE`.
