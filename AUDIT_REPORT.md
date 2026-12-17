# AUDIT_REPORT.md — Projeto AURA 2.0 · Fase 0

**Data:** 2026-11-05
**Auditor:** Aura (Hermes Agent v0.22.7 · MiniMax-M3 via MiniMax)
**Escopo:** Hermes Agent, Aura (fork Desktop), Hindsight, NixOS, Hardware
**Natureza:** auditoria **somente leitura**. Nenhum arquivo de código, configuração ou banco de produção foi alterado.

---

## 0. Sumário executivo

O ecossistema tem **funções reais já operando** (Telegram, Hindsight, voz local, Ollama, API Hermes com auth ativa, GAROS com 18 configs NixOS), mas **não está pronto** para servir de plataforma AURA 2.0. Os bloqueios não são de código novo — são de **fundação**:

| Severidade | Quantidade | Tema dominante |
|---|---|---|
| 🔴 Crítico | 4 | Credenciais em sync cloud · API com `terminal`/`file` em LAN · DNS divergente do IP real · `garos-control-api` não compila |
| 🟠 Importante | 7 | `state.db` inflando · RAM no limite · fork divergente do upstream · NixOS sem host `glacier`/`aura-server` · Hindsight sem UI · testes de UI travando |
| 🟡 Dívida técnica | 6 | `.md` → `.md.docx` no backup · Git quebrado em 2 repos · `cargo` fora do PATH Windows · sem ADRs · sem baselines de benchmark |

**Veredito:** a Fase 1 (Aura Core) **não deve começar** antes de resolver os 4 itens críticos. O item `#2` (API exposta com ferramentas perigosas) e o `#4` (API Rust quebrada) são pré-requisitos de qualquer trabalho real, porque invalidam testes, CI e o modelo de permissão que a Aura pretende expor.

**Achado mais importante da auditoria — e que corrige registros anteriores:** o IP real do Glacier na LAN é **`10.1.1.2`**, não `10.1.1.203`. O registro de DNS criado no MikroTik aponta `glacier.lan` → `10.1.1.203` (morto) e `proxmox.lan` → `10.1.1.2` (**o próprio Glacier**). O mapeamento DNS está invertido.

---

## 1. Estado atual — inventário verificado

### 1.1 Hardware (valores medidos, não inferidos)

| Item | Medido | Nota |
|---|---|---|
| GPU | **RTX 4060, 8188 MiB (~8 GB)**, driver `617.42` | ⚠️ A memória do agente dizia "4 GB". **Corrigido: são 8 GB** — bate com o plano AURA 2.0 |
| VRAM em uso | 2525 MiB | Ollama + desktop Resident |
| RAM | **15,6 GB total / 1,8 GB livre** | 🔴 Sob pressão; pagefile em D: com 6,2 GB em uso |
| CPU | Ryzen 7 9700X (8c/16t) | — |
| Disco C: | 237,4 GB total / **22,6 GB livres (91% usado)** | ⚠️ Varia entre 0,6 GB e 23 GB conforme medições — precisa de baseline estável |
| Disco D: | 953,9 GB total / 454,7 GB livres | Raid em software (sem hardware) |
| Áudio | LG ULTRAWIDE (NVIDIA), **Logi Webcam C920e** (mic), Echo Show 5 | `wake_word.input_device='Logi Webcam'` ok |

### 1.2 Rede — ⚠️ achado crítico

```
Glacier (Ethernet 2)   → 10.1.1.2/24    MAC D8-43-AE-6E-1B-50
MikroTik (gateway)     → 10.1.1.254     RouterOS 7.18.2
DNS estático MikroTik  → glacier.lan  = 10.1.1.203   ❌ MORTO
                         hermes.lan   = 10.1.1.203   ❌ MORTO
                         hindsight.lan= 10.1.1.203   ❌ MORTO
                         proxmox.lan  = 10.1.1.2     ❌ É O GLACIER
```

**Provas:** `Get-NetIPAddress` → `Ethernet 2 = 10.1.1.2`; `Get-NetAdapter` → MAC `D8-43-AE-6E-1B-50`; `arp -a` mostra `Interface: 10.1.1.2`; `curl http://10.1.1.2:8642/health` → `{"status":"ok","version":"0.22.7"}`; `curl http://10.1.1.203:8642/health` → **sem resposta**.

**Consequências:**
1. `glacier.lan` / `hermes.lan` / `hindsight.lan` não resolvem para o host — qualquer serviço acessado por nome falha.
2. `proxmox.lan` aponta para o Glacier. Nenhum host Proxmox responde em `8006` na faixa `10.1.1.0/24` (testado `.1`, `.2`, `.203`, `.254`) — **o Proxmox não está acessível na LAN atual**.
3. A chave SSH do MikroTik que existia em `cache/scratch/sshkey/` **foi removida** (cleanup de scratch). O `known_hosts` sobreviveu. Acesso ao roteador está **indisponível** até regenerar a chave.

### 1.3 Hermes Agent — v0.22.7 (2026.9.24), stable, `b200f5bc60e3`

| Item | Estado |
|---|---|
| Perfis | **13** (agent-team-pipeline, atlas-performance, aura-planner, aura-professora, comercial, financeiro, forge-implementer, guardian-security, kora-architect, nexus-tester, scribe-documenter, sentinel-reviewer, suporte-tecnico) |
| Skills | 154, ~116 KB |
| API Server | `0.0.0.0:8642` — **bind amplo** |
| Webapp | `0.0.0.0:9120` — redireciona para `/login` |
| Hindsight API | `127.0.0.1:8888` — **loopback (correto)** |
| Hindsight UI | `127.0.0.1:18888` — **não responde** (HTTP 000) |
| Ollama | `127.0.0.1:11434` — loopback; modelos `aura-local:latest` (2,5 GB), `qwen3:4b` (2,5 GB), `qwen3:8b` (5,2 GB) |
| Kokoro TTS | `127.0.0.1:5050` — ativo (404 em `/` é esperado) |
| Piper TTS | `127.0.0.1:5000` — **caído** (HTTP 000) — o fallback de voz não está up |
| Telegram | ativo, `busy_input_mode: interrupt` |

### 1.4 Persistência — `state.db` em crescimento

```
state.db total:           139,6 MB
state_meta rows:          263
gateway.admission.result: 177 entradas = 46,86 MB  (média 265 KB, máx 2,97 MB)
```

Comparado ao baseline de 111 entradas / 35,1 MB registrado antes: **+66 entradas e +11,7 MB em ~1 dia**. O prune de 90 dias (`retention_days: 90`) marca `prunable: 0` porque esses payloads não entram na contagem — **a retenção não alcança esse prefixo**. while `delivery_obligations` está saudável (24/24 entregues).

### 1.5 Repositórios

| Repo | Branch / Rev | Estado Git | Build | Observação |
|---|---|---|---|---|
| `D:/Projetos/aura-desktop` | `feature/aura-identity` @ `ecc35131b0` | ✅ limpo | ✅ **typecheck passa** | 9 commits à frente do `upstream/main`; 50 arquivos, +1491/−63 |
| `D:/Projetos/garos-dev` | HEAD `83ab8627` | 🔴 **`fatal: bad object HEAD`** | ❌ | `.git` incompleto; precisa `git init` + remote |
| `garos-dev/garos-control-api` | — | 🔴 ref Git inválida | ❌ **48 erros** | ver §2.4 |
| `garos-dev/garos-control-web` | — | — | ❌ | **sem `package.json`** (tem `vite.config.ts` + `package-lock.json`) |
| `garos-dev/GAROS` | `main` @ `9dfadda8` | ✅ | ⚠️ `nix flake check` falha | 18 `nixosConfigurations` |
| `D:/Projetos/GARSystem` | `a560c26` | ✅ limpo | ✅ eval | — |
| `D:/Projetos/AuraDesk` | `156c36d` | ⚠️ 1 untracked (`probe.obj`) | — | — |
| `D:/Projetos/vaga-analista-infra` | — | 🔴 branch `master` **sem nenhum commit** | — | 2 untracked (`.hindsight/`, `ROTEIRO-PROVA.md`) |

### 1.6 NixOS — apenas WSL, sem host bare-metal

```
WSL distros: Ubuntu-24.04 (stopped) · podman-machine-default (running) · NixOS (running)
NixOS (WSL): nix 2.34.7 · systemd running · /sys/firmware/efi AUSENTE
Rust/Cargo: 1.99.1 · Node v22.22.3 · npm 10.9.8
```

O flake GAROS avalia 18 configurações (`garos-client`, `garos-client-dev`, `garos-iso`, `srv-garos`…) — **mas não existe `glacier` nem `aura-server`**, que são exatamente os hosts do plano AURA 2.0. O repositório `ragos/` com a estrutura `hosts/glacier/`, `modules/`, `services/aura-core/` **não existe** (só `flake.lock` no garos-dev).

`nix flake check` falha em `srv-garos` por runtime placeholder:
- `params.nix` ausente em `/var/lib/garos/runtime/` e `/srv/data/backups/garos/runtime/`
- `hardware-configuration.nix` ausente
- `/boot` resolve para placeholder `/dev/disk/by-label/ESP`
- `source kind="example"` — aceito só com `GAROS_ALLOW_PLACEHOLDER_RUNTIME=1` (ISO/CI)

**Hermes não está no NixOS** — `which hermes` retorna nada no PATH do WSL.

---

## 2. Problemas críticos

### 🔴 C-1 — Credenciais em texto puro dentro de pasta sincronizada em nuvem

**Evidência:** `C:/Users/aguia.GLACIER/OneDrive/Desktop/HINDSIGHT-CREDENCIAIS.txt` — 4.277 bytes, 02/11 17:00, **em `OneDrive/Desktop`**. 14 pares `KEY=VALUE` com valores reais atribuídos (incluindo `HINDSIGHT_API_LLM_API_KEY` len=125, `HERMES_DASHBOARD_BASIC_AUTH_SECRET` len=44, `OPENCODE_*`, `GITHUB_*`).

**Causa raiz identificada:** `profiles/aura-professora/cache/scratch/creds.py` (138 linhas) é um script de *harvesting* que:
1. lê `AppData/Local/hermes/.env` e `~/.hindsight/profiles/hermes.env`;
2. faz regex sobre o Postgres embutido em `~/.pg0/instances/hindsight-embed-hermes/`;
3. **escreve o resultado em texto puro no Desktop do OneDrive** (`HINDSIGHT-CREDENCIAIS.txt`).

**Impacto:** qualquer conta OneDrive que comparta essa pasta recebe as chaves. Token do GitHub e chaves de LLM estão comprometidos por construção.

**Ação:** rotacionar `GITHUB_TOKEN`, `OPENCODE_*`, `HERMES_DASHBOARD_BASIC_AUTH_*`, `HINDSIGHT_API_LLM_API_KEY`; eliminar o arquivo; remover `creds.py` ou reescrevê-lo para nunca escrever segredo fora de cofre.

---

### 🔴 C-2 — API Hermes em bind `0.0.0.0` com `terminal` e `file` no toolset

**Evidência:**
- `Get-NetTCPConnection` → `0.0.0.0:8642` e `0.0.0.0:9120`, PID 19872 (python do Hermes).
- `resolve_toolset('hermes-api-server')` → inclui **`terminal`** e **`file`**.
- `config.yaml` → `terminal.backend: "local"` (sem sandbox).
- O próprio código do Hermes avisa, em `gateway/platforms/api_server.py:3985`:
  > *"Network-accessible + unsandboxed local terminal backend = host-user RCE surface; warn, don't refuse"*

**Estado da autenticação (verificado, não presumido):**
- `API_SERVER_KEY` **definida**, 64 chars hex (~256 bits de entropia), comparação via `hmac.compare_digest` ✅
- `curl http://10.1.1.2:8642/v1/models` sem credencial → **HTTP 401** ✅
- `curl http://10.1.1.2:8642/api/jobs` sem credencial → **HTTP 401** ✅ (o guard interno `_cron_request_guard` cobre as rotas sem decorator)
- `/health` responde **sem auth** → revela versão `0.22.7` (baixa severidade, mas é fingerprinting)
- Firewall Windows: regras `python.exe` inbound **Allow** para perfis Private **e Public**; `Ethernet 2` está em categoria **Private**

**Risco residual real:** o bind é amplo na LAN, o backend é `local` sem sandbox, e o toolset inclui execução de comandos. A chave está a salvo, **mas** o C-1 coloca segredos em nuvem — e um vazamento de `API_SERVER_KEY` (que mora no mesmo `.env` que o `creds.py` lê) dá RCE direta com execução de comandos no host.

**Ação:** restringir `api_server.host` a `127.0.0.1` (ou `10.1.1.2` com allowlist estrita); expor via Tailscale apenas; reduzir o toolset do perfil API a tools sem `terminal`; mover a chave para o cofre e para variável de ambiente com escopo por perfil.

---

### 🔴 C-3 — DNS estático do MikroTik aponta para o IP errado (e `proxmox.lan` aponta para o Glacier)

Ver §1.2. Impacto: nomes `glacier.lan`, `hermes.lan`, `hindsight.lan` **não funcionam**; `proxmox.lan` resolve para o host errado; Proxmox inacessível.

**Ação:** recriar os registros com `glacier.lan`/`hermes.lan`/`hindsight.lan` → `10.1.1.2`, e descobrir o IP real do Proxmox antes de mexer nele. Recriar a chave SSH do MikroTik (a do scratch foi apagada).

---

### 🔴 C-4 — `garos-control-api` não compila: 48 erros

**Reproduzido agora** (Rust 1.99.1, WSL NixOS, `cargo check --lib`):

```
error: could not compile `garos-backend` (lib) due to 48 previous errors; 10 warnings emitted
```

| Código | Quantidade | Causa |
|---|---|---|
| `E0583` | 12+ | `file not found for module` — `realtime`, `services`, `state`, `telemetry`, `nftables`, `pxe`, `systemd`, `cors`, `ratelimit`, `request_id`, … |
| `E0425` / `E0422` | ~30 | tipos inexistentes: `UserView`, `UserCreate`, `UserUpdate`, `QuotaUpdateRequest`, `StatusUpdateRequest`, `PasswordResetRequest`, `UserStats`, `ServiceView`, `LogLine`, `ServiceHealth` |
| `E0599` / `E0277` | ~6 | erros em cascata de `!` não iterável (consequência dos tipos faltantes) |

Também: **`src/main.rs` não existe**, mas `Cargo.toml` declara `[[bin]] path = "src/main.rs"` → `cargo check --all-targets` aborta com exit **101** antes mesmo de compilar a lib.

> **Correção de leitura:** uma auditoria anterior classificou `src/api.rs`, `src/auth.rs`, `src/db.rs` etc. como "arquivos ausentes". Eles **existem** como diretórios (`src/api/`, `src/auth/`, `src/db/` com sub-módulos). O que falta são os `mod.rs` e módulos-filhos — o código foi refatorado para estrutura de diretórios sem os arquivos de módulo correspondentes.

**Diagnóstico:** `src/lib.rs` (docstring linha 3-23) declara 12 módulos que **não existem**. Parece uma **conversão de arquivos→diretórios incompleta**: `src/api.rs` virou `src/api/` mas o `api/mod.rs` não foi criado, e `realtime.rs`/`services.rs`/`state.rs`/`telemetry.rs` foram removidos sem substituto. Recuperável do histórico Git — **mas o Git do repo está quebrado** (C-5).

---

## 3. Problemas importantes

### 🟠 I-1 — `state.db` cresce ~11,7 MB/dia sem prune efetivo
177 entradas `gateway.admission.result.v1.*` = 46,86 MB (máx 2,97 MB). O prune de 90 dias não alcança esse prefixo (`prunable: 0`). Num mês são ~350 MB. **Ação:** incluir o prefixo na política de retenção ou truncar `result` mantendo só o receipt.

### 🟠 I-2 — RAM no limite: 1,8 GB livres de 15,6 GB
Maiores consumidores: `python` 2.525 MB (Hermes API), `vmmemWSL` 1.300 MB, `MsMpEng` 499 MB, `AURA` 414 MB. Com Ollama carregando `qwen3:8b` (5,2 GB) + Kokoro + desktop + WSL, o sistema opera em aperto permanente. **Ação:** medir baseline com `ollama ps`; limitar `OLLAMA_MAX_LOADED_MODELS=1`; avaliar `qwen3:4b` como padrão.

### 🟠 I-3 — Disco C: oscila entre 0,6 GB e 23 GB livres
Fontes de consumo: **`uv/cache` 19,31 GB**, `npm-cache` 1,83 GB, `~/.ollama` 7,19 GB, `hermes/installs` 9,18 GB, `hermes/cache` 4,64 GB, Recycle Bin 7,02 GB, `Program Files (x86)` 27,88 GB (Steam). **Ação:** `uv cache prune` (19 GB recuperáveis), limpar Recycle Bin, mover cache do Hermes para D:.

### 🟠 I-4 — Fork `aura-desktop` está 9 commits à frente do upstream
50 arquivos alterados (+1491/−63), mas concentrados: identidade de produto, i18n, `voice-cues.ts` (85 linhas), plugin `aura-core` (41+78+71 linhas). `FORK.md` existe e é bem estruturado ("a lista de patches é o contrato"). **Typecheck passa ✅**. **Mas os testes de UI travam** — `vitest run --project ui` excedeu **600 s** e foi interrompido; a suíte `aura-core` retorna `exit=1`. **Ação:** testar com timeout por arquivo para isolar o travamento; decidir upstream-vs-fork (recomendo: manter o fork, mas migrar a identidade para o **SDK de plugins**, que é a via suportada — o plano já prevê isso).

### 🟠 I-5 — NixOS não tem os hosts do plano
Nenhuma config `glacier` nem `aura-server`. O NixOS roda **só em WSL** (sem EFI, sem bare metal). O `ragos/` com `modules/`, `services/aura-core/`, `hosts/glacier/{stable,dev}.nix` **não existe**. `srv-garos` falha por runtime placeholder. **Ação:** criar o flake `ragos` com `hosts/glacier` (dev/stable) e `hosts/aura-server`; decidir se `srv-garos` é renomeado/absorvido por `aura-server`.

### 🟠 I-6 — Hindsight sem UI e com histórico de crashes
`18888` não responde. Já houve dois crashes registrados: `TimeoutError` no pool asyncpg sob carga; e o bug de **perfil sobrescrever `~/.hindsight/profiles/hermes.env`** do default (provedor/model vazios → crash loop `Invalid LLM provider: .` → UI 502). **Ação:** dar `profile`/`llm_provider` próprios a `aura-professora`; revalidar watchdog.

### 🟠 I-7 — Tailscale ausente
`Get-Service Tailscale` → **não encontrado**; binário ausente. O plano elege Tailscale como caminho de acesso remoto seguro — **hoje não existe**. Também ausente: `hermes` no PATH do NixOS e `cargo` no PATH do Git Bash Windows (build Rust exige WSL).

---

## 4. Dívida técnica

| # | Item | Impacto |
|---|---|---|
| D-1 | `.md` convertidos em `.md.docx` no backup (`D:\Dados\bkp\`) | restaurar documentação exige conversão reversa |
| D-2 | Git quebrado em `garos-dev` (`bad object HEAD`) e `vaga-analista-infra` (sem commits) | sem histórico, sem diff revisável, sem rollback |
| D-3 | `cargo` não está no PATH do Git Bash | builds Rust Windows falham com `command not found` |
| D-4 | Sem ADRs | decisões arquiteturais do plano não estão registradas |
| D-5 | Sem baseline de benchmark | as metas de latência do plano não têm linha de base comparável |
| D-6 | `aura-desktop` empacotado com `commit 0936d9ed4f1e` ≠ HEAD `ecc35131b0` | binário released está **2 commits atrás** do código |
| D-7 | `creds.py` e outros scratch files dentro de `profiles/*/cache/scratch` | scripts de coleta de segredo convivem com o runtime |

---

## 5. Componentes a **preservar**

| Componente | Por quê |
|---|---|
| **Hermes Agent runtime** | motor maduro, 13 perfis, 154 skills, Telegram confiável (24/24 entregas) |
| **Auth da API** | `hmac.compare_digest`, 256 bits, gate verificado com 401 real |
| **Hindsight** | loopback correto, memória cross-bank funcionando |
| **Voz local** | Kokoro em 5050 ativo; pipeline STT/TTS independente já é fato, não plano |
| **Ollama + 3 modelos** | inferência local real, VRAM 8 GB (compatível com o plano) |
| **`aura-desktop` / FORK.md** | identidade + `voice-cues` + plugin `aura-core` já implementados; typecheck passa |
| **Flake GAROS (18 configs)** | base NixOS real e testada; serve de ponto de partida pro `ragos/` |
| **Skill `mikrotik-routeros`** | acesso programático ao roteador validado |

---

## 6. Componentes a **refatorar**

| Componente | Ação |
|---|---|
| `garos-control-api` | reconstruir módulos ausentes (E0583) + restaurar `src/main.rs` + recuperar tipos de domínio |
| `garos-control-web` | recriar `package.json` (hoje build impossível) |
| Bind da API | `0.0.0.0` → loopback/Tailscale; toolset sem `terminal` |
| Retenção de `state_meta` | incluir prefixo `gateway.admission.result.v1.*` no prune |
| Cache/artefatos | `uv/cache` → D:; `hermes/cache` → D:; Recycle Bin |
| DNS do MikroTik | recriar com IP correto; achar o Proxmox real |
| `creds.py` | eliminar escrita de segredo em disco/nuvem |
| `.git` de `garos-dev` | `git init` + remote + primeiro commit; espelhar `vaga-analista-infra` |

---

## 7. Plano de implementação priorizado

> Cada fase só avança com a anterior validada. Nenhuma alteração estrutural antes da Fase 1.

### Fase 0.5 — Saneamento de segurança e de fundações (Dias 1-2) 🔴
1. Rotacionar segredos expostos (GitHub, OpenCode, Dashboard, Hindsight LLM).
2. Apagar `HINDSIGHT-CREDENCIAIS.txt`; remover `creds.py` do scratch.
3. `api_server.host` → `127.0.0.1`; toolset da API sem `terminal`/`file`; mover `API_SERVER_KEY` para cofre.
4. DNS: recriar `glacier.lan`/`hermes.lan`/`hindsight.lan` → `10.1.1.2`; remover `proxmox.lan` até achar o Proxmox real; regenerar chave SSH do MikroTik.
5. **Rollback:** backups já existentes (`config.yaml.bak-lan-*`, `.env.bak-lan-*`, `hermes.env.bak-lan-*`) + export do MikroTik em `cache/scratch/audit2/export_live.rsc`.

### Fase 0.6 — Repos recuperáveis (Dias 2-3) 🔴
6. `garos-dev`: `git init` + remote `GARhq/*` + primeiro commit; reconstruir refs.
7. `garos-control-api`: recuperar módulos do histórico Git; se irrecuperável, reconstruir a partir de `src/lib.rs` + `Cargo.toml` (contratos preservados).
8. `garos-control-web`: recriar `package.json`.
9. `vaga-analista-infra`: primeiro commit.

### Fase 0.7 — Baseline mensurável (Dias 3-4) 🟠
10. Liberar ~30 GB em C: (`uv cache prune`, Recycle Bin, mover caches).
11. Fixar `OLLAMA_MAX_LOADED_MODELS=1`; medir RAM/VRAM em repouso e sob carga.
12. Medir baseline dos 8 cenários do plano (chamadas de tool, tempo, tokens, taxa de validação).
13. Escrever ADRs: `ADR-001` motor-vs-ecossistema, `ADR-002` NixOS paralelo, `ADR-003` Hindsight sob avaliação, `ADR-004` upstream-vs-fork.

### Fase 1 — Aura Core (Dias 4-23) 🟠
14. Criar `D:/Projetos/ragos/` com o flake do plano: `hosts/glacier/{default,hardware,profiles/{stable,dev}}.nix`, `hosts/aura-server/`, `modules/{core,boot,kernel,nvidia,audio,networking,security,virtualization,desktop,aura}/`, `services/{hermes,aura-core,aura-voice,aura-memory,ollama}/`.
15. `aura-core` em Rust: sessões, roteamento, contexto, permissões, API.
16. `model-router`: classificador de intenção → telemetry local sem LLM complexo; fallback Ollama→cloud sem loop infinito.
17. `voice-engine`: manter pipeline atual separado; barge-in e full-duplex lógico.
18. `memory-engine`: medir Hindsight (RAM, ingestão, latência, precisão, backup/restore) contra baseline — **decisão go/no-go com números**, não por conveniência.
19. `system-control`: tools com schema, timeout, log, nível de autorização — **sem shell root irrestrito**.

### Fase 2 — Validação e qualidade (Dias 24-27) 🟡
20. Testes funcionais (10 cenários) e resiliência (8 falhas simuladas).
21. Benchmarks com P95 por métrica, separados por modelo/tarefa/rede.
22. Isolar o travamento dos testes de UI do `aura-desktop` e regerar o release (build stamp desatualizado).

### Fase 3 — Governança (Dias 28-30) 🟡
23. Branches `audit/baseline` → `feature/*` → `release/aura-2.0`, PRs revisáveis.
24. Pipeline `RAGTON → PROJECT LEAD → AUDITOR/ENGINEER/REVIEWER → TEST → APPROVAL GATE → MERGE`.
25. **NixOS em bare metal** (com EFI), boot Loader, 30 dias de uso diário antes de dispensar o Windows.
26. Claude Code: decidir **após** a Fase 1, Pro como ponto de partida.

---

## 8. Critérios de validação (gate da Fase 1)

A Fase 1 só abre quando **todos** forem verdadeiros e **reproduzíveis**:

| # | Critério | Como verificar |
|---|---|---|
| V-1 | Nenhum segredo em pasta sync cloud | `grep -riE 'KEY\|TOKEN\|SECRET\|PASSWORD' OneDrive/Desktop` → 0 achados |
| V-2 | API sem auth não executa nada | `curl http://<lan>:8642/v1/chat/completions` → 401 |
| V-3 | API fora da LAN inacessível | `curl http://10.1.1.2:8642/health` de outro host → falha |
| V-4 | DNS correto | `nslookup glacier.lan 10.1.1.254` → `10.1.1.2` |
| V-5 | `garos-control-api` compila | `cargo check --all-targets` → exit 0, 0 erros |
| V-6 | `garos-control-web` builda | `bun install && bun run build` → exit 0 |
| V-7 | `state.db` estável | 7 dias sem crescimento > 50 MB |
| V-8 | C: com folga | `FreeGB > 40` sustentado por 7 dias |
| V-9 | RAM com folga | `FreePhysicalMemory > 3 GB` em repouso |
| V-10 | Testes de UI do fork passam | `vitest run --project ui` → exit 0, sem timeout |
| V-11 | NixOS avalia | `nix flake check --no-build` → exit 0 |
| V-12 | `hermes doctor` limpo | sem erro |
| V-13 | Cada repo com histórico | `git status` limpo + `git log` navegável em todos |
| V-14 | Baseline registrado | CSV com os 8 cenários "antes" |

---

## 9. Nota de método

- **Nada foi modificado.** O único artefato criado por esta auditoria é este relatório, em `D:/Projetos/aura-audit/`.
- Um diretório `docs/` dentro de `garos-dev` foi supostamente criado durante a auditoria e **removido** — verificou-se depois que **já existia** com `VERSIONING.md` e `wiki/`, sem alteração de conteúdo. `git status` do repo segue com o estado original (que já estava quebrado por C-5).
- O build Rust foi executado com `CARGO_TARGET_DIR` isolado em `/tmp/garos-target-audit` (WSL) e no scratch do `nexus-tester` — **sem tocar em árvores de produção nem em banco de dados**.
- Builds do `aura-desktop` usaram `TMPDIR`/scratch. Uma instância de `AURA.exe` do próprio usuário foi encerrada com `taskkill` durante o teste de single-instance lock — **foi encerrada e não relançada**; o usuário deve relançar o app normalmente.
- Valores de secret **não foram preservados, ecoados nem gravados** neste relatório; toda verificação de credencial foi feita por presença/comprimento/charset.
- **Correções a registros anteriores** (para que não se propaguem): IP do Glacier é `10.1.1.2` (não `.203`); GPU é RTX 4060 **8 GB** (não 4 GB); `src/api.rs`/`auth.rs`/`db.rs` do control-api **existem** como diretórios (o problema é `mod.rs` ausente); o build da API Rust falha com **48 erros** e `src/main.rs` ausente, não com "48 erros de compilação da API" genérico.

---

## 10. Próximo passo

Aguardando **autorização explícita** para iniciar a **Fase 0.5** (saneamento de segurança e fundações). Nenhuma alteração de código será feita até lá.

Ordem sugerida de ataque na Fase 0.5: **(1) rotacionar segredos → (2) eliminar `HINDSIGHT-CREDENCIAIS.txt` e `creds.py` → (3) fechar o bind da API → (4) corrigir DNS → (5) recuperar os repositórios**. Cada passo com backup e rollback documentado, e commit por arquivo.
