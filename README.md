# esforço certo

[![esforço certo](guia/assets/banner.jpg)](https://inematds.github.io/esforco-certo/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O esforço certo é um kit gratuito para quem usa o Claude Code em projetos e robôs. Ele lê as configurações, os agentes e os scripts do seu projeto e mostra em que modelo (Fable, Opus, Sonnet, Haiku) e em que esforço cada coisa roda — esforço é quanto o modelo pensa antes de responder, de `low` a `max`. Ele aponta o que está caro sem precisar, traz uma regra pronta para colar no seu CLAUDE.md e um teste que roda o mesmo trabalho em dois esforços, pela sua assinatura, para você comparar. Precisa de Python 3 e, para o teste, do Claude Code; a auditoria não usa internet nem API.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/esforco-certo/guia/**

## Por quê

Na página de lançamento do Claude Fable 5.2 (09/11/2026), a Anthropic recomenda começar no **Opus 5.5** para a maioria do
código e do trabalho do dia a dia, e subir para o Fable só no trabalho mais difícil. No gráfico de custo por tarefa do
teste FrontierCode 2.0 da mesma página:

| Combinação | Nota | Custo por tarefa (lido no gráfico) |
|---|---|---|
| Fable 5.2 · high | 45,3% | ~US$ 7 |
| Opus 5.5 · melhor | 45,5% | ~US$ 13 |
| Fable 5.2 · xhigh | 49,1% | ~US$ 15 |
| Fable 5.2 · max | ~45,7% | ~US$ 45 |

O Max fez menos que o Xhigh e custou cerca de 3×. Em outro teste (desenho de hardware) o melhor veio no Max — por isso a
regra é **Max não é padrão; meça**. E a tabela de notas é sempre no esforço mais alto, enquanto o Claude Code vem no
medium por padrão.

## Começo rápido

```bash
git clone https://github.com/inematds/esforco-certo.git
cd esforco-certo
python3 auditar.py ~/meu-projeto --home          # quem roda em qual modelo/esforço, e o que está caro
cat politica/CLAUDE-esforco.md >> ~/meu-projeto/CLAUDE.md
./ab.sh "Revise src/ e liste os 5 riscos mais graves" --dir ~/meu-projeto   # mesmo trabalho, 3 combinações
```

## Conteúdo

| Arquivo | O que faz |
|---|---|
| `auditar.py` | Lê `.claude/settings*.json` (`model`, `effortLevel`, `modelSettings.<modelo>.effortLevel`), agentes, skills, comandos, scripts, timers e código que chama a API. Alertas: `MAX`, `PADRAO_ALTO`, `FABLE_PADRAO`. Opções: `--home`, `--json`, `--estrito` (CI), `--anonimo`, `--docs`. |
| `ab.sh` | Roda o mesmo pedido com `claude -p` em 2+ combinações `modelo:esforço` (padrão `opus:high fable:medium fable:high`). Só leitura por padrão; `--editar` usa uma git worktree do último commit por combinação (commite antes; ela vem sem `node_modules`/`.venv`) e `--checar "<cmd>"` roda o seu teste — instale as dependências nele, ex.: `--checar "npm ci && npm test"`. Quadro com tempo, tokens, custo equivalente e o modelo que rodou de verdade. Usa a assinatura (tira `ANTHROPIC_API_KEY` do ambiente). |
| `politica/CLAUDE-esforco.md` | Bloco pronto para o CLAUDE.md/AGENTS.md. |
| `politica/comparar-modelos.md` | Protocolo para comparar dois modelos sem se enganar: separa capacidade, interpretação e esforço em 3 experimentos (mesmo orçamento, melhor esforço, mesmo resultado) + ficha de avaliação às cegas. |
| `agentes/` | `dia-a-dia` (Opus, medium), `trabalho-longo` (Fable, high), `mecanico` (Haiku, low). |
| `resets.md` | Roteiro para gastar os resets do Fable (promoção até 16/11/2026) num trabalho longo. |
| `exemplos/` | Relatório do projeto de teste e o resumo de uma máquina de produção. |
| `tests/` | 19 testes sem rede: `python3 -m unittest discover tests`. |

## Quanto custa

O guia e o kit são gratuitos, e a auditoria não gasta IA. Para o teste e os agentes, você precisa de uma assinatura que dê acesso ao Claude Code: eles gastam o limite do plano, sem cobrança por uso no modo padrão. Confira o preço no site oficial.

- **🧠 IA:** O teste faz o mesmo trabalho em 3 combinações de modelo e esforço, se você não mudar. Cada rodada gasta o limite do plano. Os agentes do kit também gastam.
- **⚙️ Programa, sem IA:** A auditoria lê os arquivos do projeto e aponta o que está caro. Roda no seu computador com Python 3, sem internet e sem gastar IA.
- **🔌 Serviço externo:** Nenhuma no modo padrão: o teste retira a chave da API do ambiente. Só usa a API, que cobra por uso, se você ligar isso de propósito.

## O que vem no kit

Este kit serve para você ver em que modelo e esforço o seu projeto roda o Claude, achar o que está caro sem precisar e comparar opções no seu próprio trabalho. Para isso, você recebe:

**As peças principais**

- **[Auditoria de modelo e esforço](auditar.py)**: lê configurações, agentes e scripts e lista o modelo e o esforço escritos em cada lugar, com alertas e dicas.
- **[Teste lado a lado](ab.sh)**: roda a mesma tarefa em duas ou mais combinações e monta um quadro com tempo, tokens (texto gerado) e custo equivalente.
- **[Regra pronta para colar](politica/CLAUDE-esforco.md)**: diz à sua IA qual modelo e esforço usar no dia a dia, no trabalho difícil e na tarefa mecânica.
- **[Três agentes prontos](agentes/)**: separam o trabalho comum, o longo e o mecânico, cada um com modelo e esforço já definidos.
- **[Método para comparar modelos](politica/comparar-modelos.md)**: explica três experimentos e traz uma ficha de notas para separar capacidade, interpretação e esforço.

**O que vem junto**

- **[Roteiro para um trabalho longo](resets.md)**: guia a escolha, o preparo e o fechamento de um trabalho longo no Fable; foi feito para a promoção que acabou em 16/11/2026.
- **[Exemplos de relatório](exemplos/)**: mostram a auditoria de um projeto de teste e o resumo de uma máquina de produção, com os alertas achados.
- **[Testes do kit](tests/)**: conferem, sem usar internet, se a auditoria acha o que deve e se o teste lado a lado recusa pedidos errados.

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/inematds/esforco-certo.git` | 🧠 você |
| 2 | Auditar o projeto | `python3 auditar.py <pasta> --home` | ⚙️ script |
| 3 | Decidir o padrão com os alertas | ler o relatório; mudar `model`/`effortLevel` à mão | 🧠 você |
| 4 | Colar a regra e os agentes | `cat politica/CLAUDE-esforco.md >> CLAUDE.md` · `cp agentes/*.md .claude/agents/` + `git commit` | 🧠 você |
| 5 | Medir no seu trabalho (para comparar modelos: os 3 experimentos de `politica/comparar-modelos.md`) | `./ab.sh "<tarefa>" --dir <pasta> [--editar --checar "<teste>"]` | 🤖 `claude -p` |
| 6 | Travar no CI | `cp auditar.py <projeto>/tools/` · no CI: `python3 tools/auditar.py . --estrito` | ⚙️ script |
| 7 | Gastar os resets num trabalho longo | seguir `resets.md` | 🧠 você + 🤖 |

## Limites

- A auditoria acha o que está escrito; não sabe o que um script decide em tempo de execução (modelo vindo de variável aparece como `variavel`).
- O custo do `ab.sh` é o que o Claude Code calcula pela tabela da API; na assinatura você paga em limite, não em dólar.
- Números do Fable 5.2 e do Opus 5.5: testes da própria Anthropic, lidos em 09/11/2026.

Projetos e cursos gratuitos: https://inema.club
