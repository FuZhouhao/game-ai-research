# 源文归档｜pixel-artist-skill：带 CNN 风格批评家的像素画 Claude Code 技能

- **原始 URL**：https://github.com/leonardo-moraes360/pixel-artist-skill
- **抓取日期**：2026-12-01
- **类型**：GitHub 仓库
- **关联条目**：条目 4（daily/details/2026-12-01-open-toolchain.md）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 用 3045 张开放授权 sprite 训练的 ~29 万参数 CNN 作「像素风格批评家」，在 32×32 裁片上检出 6 类典型缺陷（flat shading、pillow shading、宽色带、噪声、死黑描边、重采样），CPU 可训可推。
2. 以 `claude plugin marketplace add` 一行安装或拷贝进 `~/.claude/skills`——与我们的 Claude Code 工作流直接兼容的分发格式。
3. 数据集按来源组划分 split 且逐项保留原授权（CC0/OGA-BY/CC-BY/CC-BY-SA/GPL）——训练数据授权清点做法值得写进资产审计。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/leonardo-moraes360/pixel-artist-skill，抓取 2026-12-01）。

# pixel-artist-skill

Skill **pixel-artist** para agentes (Claude Code, claude.ai e compatíveis): cria e revisa pixel art de jogos — personagens, NPCs, tiles, props, animações e spritesheets — em modo chibi, realista ou hiper-realista, para Aseprite e engines 2D/2.5D.

Inclui os artefatos que sustentam a skill: o modelo local **pixely** (crítico de estilo + classificador de categoria), o dataset de 3.045 sprites com licença aberta usado no treino e o experimento de replicação que originou as regras.

## Instalar

**Claude Code (plugin):**

```bash
claude plugin marketplace add leonardo-moraes360/pixel-artist-skill
claude plugin install pixel-artist@pixel-artist-skill
```

**Cópia direta para `~/.claude/skills`:** `git clone` este repositório e rode `./install.sh` (opções: `--project`, `--with-deps`).

**claude.ai:** `./scripts/package_skill.sh` e envie `dist/pixel-artist.zip` em Configurações → Capacidades → Skills.

Detalhes, verificação e estrutura: [AGENTS.md](AGENTS.md).

## pixely

Modelo pequeno de visão computacional (CNN, ~290 mil parâmetros) treinado no dataset deste repositório, com split por grupo de origem (treino/validação/teste). Duas cabeças:

- **crítico**: detecta em um recorte 32×32 se a arte está limpa ou tem um defeito típico (sombreamento flat, pillow shading, bandas largas, chuvisco, contorno preto chapado, reamostragem);
- **categoria**: personagem, NPC/monstro, prop, tile, efeito, UI, retrato ou cenário.

Ver [pixely/README.md](pixely/README.md) (treino na CPU ou na GPU) e [pixely/MODEL_CARD.md](pixely/MODEL_CARD.md).

## Licenças e políticas

- Código, skill e documentação: [MIT](LICENSE).
- Dataset `pixely/data/`: cada item mantém a licença da fonte (CC0 para Dungeon Crawl e Superpowers; OGA-BY / CC-BY / CC-BY-SA / GPL para os personagens LPC compostos). A licença MIT não se aplica a esses itens. Atribuições em [pixely/data/ATRIBUICOES.md](pixely/data/ATRIBUICOES.md).
- [Como contribuir](CONTRIBUTING.md) · [Código de conduta](CODE_OF_CONDUCT.md) · [Segurança](SECURITY.md)
