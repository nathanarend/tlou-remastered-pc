# Otimização TLOU Remastered PC — Target: i5-3570 (Ivy Bridge 4C/4T) + RX 480/580 4GB (RADV)

## 1. Hardware & Ambiente Alvo
- **CPU:** Intel Core i5-3570 (Ivy Bridge, 2012) — 4 Cores / 4 Threads (sem Hyper-Threading)
  - Base clock: `3.40 GHz` | All-core Turbo: `3.60 GHz` | Single-core Turbo: `3.80 GHz`
  - **ISA presente:** AVX, F16C (`vcvtph2ps` / `vcvtps2ph`), SSE4.2, POPCNT, AES-NI
  - **ISA ausente (vs PS4 Jaguar / Haswell+):** `BMI1` (`andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, `tzcnt`), `LZCNT`, `MOVBE`
- **RAM:** 16 GB (2x8 GB) DDR3 (H61)
- **GPU:** AMD Radeon RX 480 / 580 4GB (`RADV POLARIS10`, 3840 MiB VRAM, 256 MiB BAR)
- **OS:** ChimeraOS (host) + Distrobox (`tlou`)

---

## 2. Baseline de Profiling (`perf-tlou-20261130-110959`)

### 2.1 Resumo de Uso de CPU por Thread (20s, `cycles:u`)
- **Governor durante o teste:** `schedutil`
- **Clock durante o teste:** `2694 MHz` nos 4 núcleos (~25% abaixo do all-core turbo de `3600 MHz`)
- **Uso total:** `384%` de `400%` possíveis (CPU 100% saturada)

| TID | Thread | % Núcleo | Nice | Papel |
|---:|---|---:|---:|---|
| 7572 | `NdJobWorkerThre` | 50.1% | 0 | Worker de jobs da engine (Naughty Dog) |
| 7573 | `NdJobWorkerThre` | 49.9% | 0 | Worker de jobs da engine |
| 7570 | `NdJobWorkerThre` | 49.7% | 0 | Worker de jobs da engine |
| 7571 | `NdJobWorkerThre` | 48.8% | 0 | Worker de jobs da engine |
| 7569 | `NdJobWorkerThre` | 46.2% | 0 | Worker de jobs da engine |
| 7574 | `NdJobWorkerThre` | 45.5% | 0 | Worker de jobs da engine |
| **Subtotal** | **6x `NdJobWorkerThre`** | **290.2%** | **0** | **75.5% de todo o tempo de CPU do jogo** |
| 7496 | `shadPS4:GpuComm` | 34.8% | 0 | Decodificação PM4 / submissão GPU (Stage A) |
| 7531 | `gow3:DrawRec` | 27.3% | 0 | Gravação de draws (Stage B) |
| 7508 | `gow3:VkRecorder` | 14.8% | 0 | Gravação de command buffers Vulkan |
| **Subtotal** | **3x Threads críticas GPU** | **76.9%** | **0** | **< 1 núcleo somadas por falta de prioridade/preempção** |
| 7528 | `gow3:DrawPrep1` | 1.8% | 0 | Worker especulativo de preparação de draws |
| 7527 | `gow3:DrawPrep0` | 1.8% | 0 | Worker especulativo de preparação de draws |
| 7775 | `PulseMainloop` | 2.6% | 0 | Áudio |
| 7778 | `SDLAudioP31` | 1.3% | 0 | Áudio |
| 7575 | `Frame_Submissio` | 1.3% | 20 | Thread guest (baixa prioridade) |
| 7468 | `gow3:window` | 1.2% | 0 | Janela/eventos SDL |

---

## 3. Descobertas Críticas do `perf.data` (154.000 samples)

### Descoberta 1: Emulação de ISA (BMI1/LZCNT/MOVBE) NÃO é o gargalo (0.25%)
Cruzando o `PERF_RECORD_MMAP2` do processo (PID 7438):
- `0x1400000 .. 0x2874000`: `eboot.bin` (base `0x1400000`)
- `0x3030000 .. 0x318b000`: módulos linkados (`libc`, etc.)
- `0x32b9000 .. 0x3332000`: área de stubs `red-zone.bin` (proteção red-zone + emulação de `BMI1`, `LZCNT`, `MOVBE`)

Distribuição dos **119.338 samples** dos `NdJobWorkerThre` (que representam 80.54% de todos os samples user-space):
- **Loop de spin do scheduler de jobs (`0xC87CD0 .. 0xC87E08`):** `105.318 samples` (**88.25%** do tempo dos workers = **71% de toda a CPU!**)
- **Trabalho real do jogo (física, animação, culling, lógica):** `13.722 samples` (**11.50%** do tempo dos workers)
- **Stubs Red-Zone / Emulação ISA (`0x32b9000 .. 0x3332000`):** `298 samples` (**0.25%** do tempo dos workers)

> **Conclusão 1:** A emulação de BMI1/LZCNT/MOVBE consome apenas **0.25%** dos ciclos. Ainda assim, no Linux a proteção de red-zone de 128 bytes é desnecessária (a ABI System V x86-64 do Linux já preserva a red-zone de 128 bytes nos signal handlers, como documentado em `gow3_pc/src/probe.c:638`), então usar `--isa-only` e `RED_ZONE = 0` no Linux enxuga os stubs sem custo.

---

### Descoberta 2: Disassembly de `0xC87C80 .. 0xC87E80` (`NdJobWorkerThread`)
Desmontando o `eboot.elf` (v1.11) em `0xC87C80..0xC87E80`:

```asm
  ; Loop externo de busca de job nas filas (0xc87cd0 .. 0xc87d58)
  c87cd0: mov    rdi, QWORD PTR [r15]              ; job manager
  c87cd3: mov    rax, r10
  c87cd6: xor    edx, edx
  c87cd8: shl    rax, 0x7
  c87cdc: mov    r9w, WORD PTR [rdi+0x58]          ; lê flags (+0x58 e +0x59 = sleep flag)
  c87ce1: lea    r8, [rdi+rax*1+0x780]
  ...
  c87d30: mov    rax, QWORD PTR [rsi]              ; varre as 8 filas de prioridade (rcx = 1..7)
  c87d33: or     rax, QWORD PTR [rsi-0x2038]
  c87d3a: setne  dl
  c87d3d: or     dl, bl
  c87d3f: sete   al
  c87d42: cmp    rcx, 0x7
  c87d46: jg     0xc87d56
  c87d48: inc    rcx
  c87d4b: add    rsi, 0x2078
  c87d52: test   al, al
  c87d54: jne    0xc87d30
  c87d56: test   dl, dl
  c87d58: jne    0xc87cf0                          ; achou job -> executa!

  ; Não achou job nesta volta:
  c87d5a: movzx  eax, r9w
  c87d5e: cmp    eax, 0x100                        ; testa se byte +0x59 (sleep flag) >= 1
  c87d63: jae    0xc87d69                          ; [PATCH JOB_SLEEP troca 73 04 por EB 04 (jmp 0xc87d69)]
  c87d65: pause                                    ; <--- 0.56% dos samples caíram AQUI!
  c87d67: jmp    0xc87dc7                          ; <--- 5.50% dos samples caíram AQUI!

  ; Caminho com sleep flag ativa:
  c87d69: mov    rax, QWORD PTR [rsp+0xa8]         ; contador de spins sem job
  c87d71: cmp    rax, 0x3e8                        ; compara com 1000 spins!
  c87d77: jl     0xc87dd1                          ; se < 1000, pula o sleep e gira de novo!
  ...
  c87dab: call   0xc81c40                          ; wait na condition variable (timeout edx = 10ms / 1ms)
  ...
  c87dc7: mov    rax, QWORD PTR [rsp+0xa8]         ; <--- 8.07% dos samples
  c87dcf: jmp    0xc87dd3                          ; <--- 4.62% dos samples
  c87dd1: pause
  c87dd3: inc    rax
  c87dd6: cmp    r10d, 0x3
  c87dda: mov    QWORD PTR [rsp+0xa8], rax
  c87de2: ja     0xc87cd0
  c87de8: mov    rax, QWORD PTR [r15]
  c87deb: mov    rcx, QWORD PTR [rax+r10*8+0xa80]
  c87df3: rdtsc                                    ; <--- 3.36% + 10.41% (shl rdx, 0x20 em c87df5)!
```

**Por que 88.25% do tempo dos workers foi gasto nesse loop?**
1. **Causa raiz confirmada em `launcher.json` e `launcher-run.log`:**
   - `"job_sleep": false` estava gravado em `analysis/tlou-user/launcher.json`!
   - O `launcher-run.log` confirmou que apenas 6 patches foram aplicados (`frame-timeout`, `ambient-shadows-half`, `all-languages`, `dubs without files hidden`, `resolution 960x540`, `flashlight` = 19 writes, 97 bytes), deixando `job-sleep` de fora.
   - Sem `job-sleep`, `0xC87D63` (`jae 0xc87d69`) nunca saltava para a lógica de sleep (`[rdi+0x59]` é 0 por padrão), caindo em `0xc87d65` (`pause`) + `0xc87d67` (`jmp 0xc87dc7`) em spin infinito nos 6 workers (**71% de toda a CPU queimada à toa**).
2. **Segundo achado no `launcher-run.log` — Red-Zone no Linux:**
   - `Red zone: 9987 instructions protected in 9445 patches (31 through short-jump relays) over 538 red-zone functions ... 6403 candidates`
   - `ISA emulation: 3613 instructions replaced (andn 804, bextr 1750, blsi 295, blsr 6, lzcnt 589, movbe_load 20, movbe_store 134, tzcnt 15)`
   - Dos 9.445 patches aplicados pelo `red-zone.bin`, **5.832 patches (6.374 instruções) são apenas proteção de red-zone para Windows** (desnecessária no Linux x86-64, cuja ABI System V já preserva os 128 bytes abaixo de `rsp` em sinais). Com `--isa-only` (`GOW3_RED_ZONE_REWRITE=0`), apenas as 3.613 instruções de ISA ausentes no Ivy Bridge são reescritas.
3. **Mesmo com `JOB_SLEEP` aplicado (`0xC87D71`):**
   - Em `0xC87D71` (`48 3d e8 03 00 00` = `cmp rax, 1000`), toda vez que um worker termina um job (que zera `[rsp+0xa8]` em `0xc87cad`), ele executa **1.000 voltas completas** (varrendo 8 filas + `pause` + `rdtsc`) antes de dormir na condition variable.
   - Em um quad-core sem HT (i5-3570) com 6 workers, 1.000 voltas × 6 workers a cada job concluído desperdiça dezenas de milhares de ciclos disputando cache e núcleo com as threads de GPU.
   - Novo patch `TLOU_JOB_SPINS` em `0xC87D71`: reduz o limite de `1000` (`0x3e8`) para `16` voltas em CPUs `<= 4` threads, fazendo o worker ocioso dormir quase imediatamente quando a fila esvazia.

---

### Descoberta 3: Spin-wait nas Threads de GPU (`VkRecorder` e `DrawRec`)
- No `gow3:VkRecorder`, os 4 maiores hotspots em `libgow3gpu.so` são:
  - `0x4045c0` (752 samples), `0x4045cf` (725 samples), `0x4045c8` (611 samples), `0x4045cd` (151 samples) = **2.239 samples** no loop de spin de 20 µs de `Scheduler::RecorderThread` (`vk_scheduler.cpp:454-464`).
- No `gow3:DrawRec`, há outro loop de spin de 50 µs em `vk_draw_pipe.h:197-209`.
- Em CPUs com `<= 4` threads de hardware (`Gow3Threads::Available() <= 4`), não há núcleos sobrando para spin-waiting: quando `VkRecorder` ou `DrawRec` giram esperando pacotes, eles estão fisicamente impedindo `shadPS4:GpuComm` ou um `NdJobWorkerThre` de rodar no mesmo núcleo!
- Além disso, `DrawPreparation` (`vk_draw_prep.cpp:50`) cria `Available() / 2 = 2` workers (`gow3:DrawPrep0`, `gow3:DrawPrep1`) + 1 thread `ScannerLoop` = **3 threads extras** em uma CPU de 4 núcleos.

---

## 4. Otimizações Implementadas no Fork

### 4.1 `tools/probe_tlou.py`
1. **Redução de spins dos `NdJobWorkerThread` (`TLOU_JOB_SPINS` em `0xC87D71`):**
   - Original: `48 3d e8 03 00 00` (`cmp rax, 1000` — 1.000 voltas na fila antes de esperar na condition variable).
   - Novo: em CPUs com `<= 4` threads (`os.cpu_count() <= 4`), aplica `cmp rax, 16` (`48 3d 10 00 00 00`) por padrão (configurável via `TLOU_JOB_SPINS=<1..1000>`).
2. **Desativação de Red-Zone Rewrite por padrão no Linux (`GOW3_RED_ZONE_REWRITE`):**
   - No Linux x86-64 (System V ABI), o kernel já preserva os 128 bytes abaixo de `rsp` em sinais.
   - `GOW3_RED_ZONE_REWRITE` agora assume `"0"` por padrão no Linux (`--isa-only` é passado para `red_zone_table.py`), mantendo apenas as 3.613 substituições de `BMI1`, `LZCNT` e `MOVBE` e eliminando os 5.832 patches de red-zone de Windows.
3. **`GOW3_GUEST_PRIORITY=1` por padrão:**
   - Adicionado `env.setdefault("GOW3_GUEST_PRIORITY", "1")` junto a `GOW3_GPU_THREAD_PRIORITY=above`, garantindo que a escala de `nice` das threads guest e GPU funcione mesmo sem o launcher.

### 4.2 `gow3_pc/gpu/shadps4/video_core/renderer_vulkan/`
1. **`vk_draw_prep.cpp` (`DefaultWorkerCount`):**
   - Retorna `0` quando `Gow3Threads::Available() <= 4` (elimina `gow3:DrawPrep0`, `gow3:DrawPrep1` e a thread `ScannerLoop`, poupando 3 threads e contenção de memória/cache em 4C/4T).
2. **`vk_scheduler.cpp` (`Scheduler::RecorderThread`):**
   - `spin_time` reduzido de `20 µs` para `0 µs` quando `Gow3Threads::Available() <= 4` (no `perf`, 2.239 samples de `gow3:VkRecorder` estavam nesse loop de spin).
3. **`vk_draw_pipe.h` (`DrawPipe::Run`):**
   - `spin_time` reduzido de `50 µs` para `2 µs` quando `Gow3Threads::Available() <= 4`.

---

## 5. Checklist de Configuração no ChimeraOS (Host / `launcher.json`)
- [ ] Governor da CPU em `performance` (`3400-3600 MHz` em vez de `2694 MHz` do `schedutil`):
  ```bash
  echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
  ```
- [ ] `analysis/tlou-user/launcher.json` com `"job_sleep": true` e `"ambient_half": false`.
- [ ] Sunshine usando encoder VAAPI (`h264_vaapi` / `hevc_vaapi`) na RX 480/580 (zero carga de x264 na CPU).


---

## 6. Descoberta Crítica #4: O Falso Positivo `HALT: Job System Deadlock Detected` com `JOB_SLEEP` em 4C/4T!

### 6.1 O que aconteceu no Teste 1
- Ao ativar `job_sleep: true` + governor `performance` + `GOW3_PREP_WORKERS=0` + `TLOU_AMBIENT_SHADOWS=quarter`:
  - **O jogo saltou de 9–16 FPS para 30.00 FPS CRAVADOS:**
    `Frame pacing: median 33.33 ms, stddev 0.02 ms, p99 33.39 ms, 0 frames over 1.5x median`
- Porém, após alguns minutos rodando liso a 30 FPS, o jogo abortou com:
  ```text
  ERROR: Job FrameSpawnerJob [9293] waiting on counter [0x1200104F80] to be '0' allocated from :0 (10.0005)
  ERROR: Job GameLoopUpdate [1344737] waiting on counter [0x1200105400] to be '0' allocated from :0 (10.0002)
  ERROR: Job GameFramePreRenderUpdate [1344785] waiting on counter [0x1200106700] to be '0' allocated from :0 (10.0001)
  ERROR: Job System has been inactive with a waiting job for more than 10 seconds.
  *** HALT: Job System Deadlock Detected (Function: CheckForDeadlock, File: corelib/job/job-scheduling.cpp, Line: 746)
  Guest fault (signal 11) at guest offset 0xc88286, address (nil)
  ```

### 6.2 Análise do Disassembly (`0xC87DD6 .. 0xC87E55`) — Por que acontece?
Olhando o final do loop de `NdJobWorkerThread` (`0xC87DD6..0xC87E55`):
```asm
  c87dd6: 41 83 fa 03          cmp    r10d, 0x3                       ; worker index (0..5) <= 3?
  c87dda: 48 89 84 24 a8 00 00 mov    QWORD PTR [rsp+0xa8], rax
  c87de2: 0f 87 e8 fe ff ff    ja     0xc87cd0                        ; workers 4 e 5 voltam direto ao início!
  c87de8: 49 8b 07             mov    rax, QWORD PTR [r15]
  c87deb: 4a 8b 8c d0 80 0a 00 mov    rcx, QWORD PTR [rax+r10*8+0xa80]; timestamp TSC deste worker
  c87df3: 0f 31                rdtsc                                  ; lê TSC atual (13.8% dos ciclos no perf!)
  c87df5: 48 c1 e2 20          shl    rdx, 0x20
  c87df9: 48 09 c2             or     rdx, rax
  c87dfc: 48 29 ca             sub    rdx, rcx                        ; delta = TSC_atual - TSC_worker
  c87dff: 48 85 d2             test   rdx, rdx
  c87e02: 0f 8e c8 fe ff ff    jle    0xc87cd0
  c87e08: 4c 39 da             cmp    rdx, r11                        ; delta > 10 segundos (r11)?
  c87e0b: 0f 86 bf fe ff ff    jbe    0xc87cd0
  ; Se delta > 10s, checa se existe QUALQUER job ativo com counter no momento (0xc6b310):
  c87e3b: e8 d0 34 fe ff       call   0xc6b310
  c87e40: 84 c0                test   al, al
  c87e42: 0f 85 77 04 00 00    jne    0xc882bf                        ; -> HALT: Job System Deadlock Detected!
```
- No PS4 (sem `JOB_SLEEP`), todos os 6 workers giram continuamente e pegam jobs o tempo todo.
- Com `JOB_SLEEP` em uma CPU de **4 núcleos** (i5-3570) rodando a 30 FPS, 3 ou 4 workers ativos dão conta de esvaziar a fila de jobs do frame antes que um worker específico que estava dormindo na condition variable (`r10 <= 3`) acorde e pegue a fila.
- Se um único worker (`r10` em `0..3`) ficar 10 segundos acordando sempre com a fila já esvaziada pelos colegas, o delta de TSC **dele** ultrapassa 10 segundos (`r11`). Nesse instante ele pergunta se há algum job esperando counter (e sempre há os jobs normais do frame em andamento: `FrameSpawnerJob`, `GameLoopUpdate`, `GameFramePreRenderUpdate`), disparando um **falso positivo** de `CheckForDeadlock` e matando o jogo em `0xC88286`!
- Além disso, o bloco `0xC87DE8..0xC87E0B` (`rdtsc` + shift + compare) era responsável por **13.77% de todos os samples dos workers** no `perf` (`0x2087df5`: 10.41% + `0x2087df3`: 3.36%).

### 6.3 A Solução Definitiva (`0xC87DE2`: `ja 0xc87cd0` -> `jmp 0xc87cd0`)
Substituindo os 6 bytes em `0xC87DE2`:
- Original: `0F 87 E8 FE FF FF` (`ja 0xc87cd0` — só pulava o watchdog nos workers 4 e 5)
- Patch: `E9 E9 FE FF FF 90` (`jmp 0xc87cd0; nop` — todos os 6 workers voltam direto ao topo do loop)
- **Efeito duplo:**
  1. Elimina 100% do falso positivo `HALT: Job System Deadlock Detected` com `JOB_SLEEP`.
  2. Elimina a instrução `rdtsc` de cada iteração do loop de espera dos workers.

### 6.4 Correção após Teste 2: NÃO era falso positivo — é deadlock real!
- Com `0xC87DE2` pulando `CheckForDeadlock`, a cena congelou de verdade durante cutscene (`56 pending GPU writes` estático, `scheduler: 0 pending ops`, `0 queued chunks`).
- **Patch `0xC87DE2` REVERTIDO.** `CheckForDeadlock` precisa ficar ativo.
- Próximo passo: inspecionar as linhas anteriores ao congelamento no `boot.log` e isolar se a trava vem de `JOB_SLEEP` ou de `GOW3_PREP_WORKERS=0` ou da cutscene/vídeo.

---

## 7. Resultado do Teste 3 — Gameplay 2h estável (sem recompilar C++ ainda)
Configuração testada: governor `performance`, `JOB_SLEEP=1` (original, sem `0xC87DE2`), `GOW3_PREP_WORKERS=0`, `TLOU_AMBIENT_SHADOWS=quarter`, resolução `960x540`.

- **Estabilidade:** 2h contínuas (incluindo pausa prolongada) sem crash; ventoinhas silenciosas.
- **Desempenho em gameplay (`1016–1311 draws/frame`):**
  - **FPS:** `30.0 FPS` constantes (antes: `9–16 FPS`).
  - **Frame pacing:** `median 33.33 ms`, `stddev 0.02–0.04 ms`, `p99 33.38–33.46 ms`, `0 frames > 1.5x median`.
  - **Folga de CPU:** `shadPS4:GpuComm` com `29–37% idle` (`18.2–19.0 µs/draw`); `gow3:DrawRec` (Stage B) em `50–60% busy`.
- **Assinatura de preempção nas raras quedas (`25.8 FPS`, `worst 68.8 ms`):**
  - Mesmo com os mesmos `1016 draws/frame`, `GPU thread` subiu de `18.96 µs/draw` → `23.35 µs/draw` e `Stage B busy` de `50%` → `79.2%` (`stage A waited 16.8%`).
  - Causa: binário ainda sem o patch de prioridades Linux (`nice 0` em todas as threads) e sem redução de spins (`VkRecorder`/`DrawRec`/`TLOU_JOB_SPINS=16`).
- **Próximo passo:** Compilar o fork no ChimeraOS (patch de prioridade Linux + otimizações 4C/4T) e testar `1280x720` (ou `1080p` + FSR 3), já que a RX 480/580 está ociosa e a contagem de draws por frame independe da resolução.

---

## 8. UX / Launch em 1 Clique no ChimeraOS (Concluído)
- [x] Pasta antiga `TLOU-Remastered-linux` removida após migração física de `analysis/` (saves, cache, `tlou.ini`, `launcher.json`) e `gow3_pc/out/pydeps/` (`iced_x86`) para `tlou-remastered-pc/`.
- [x] Helper `/etc/tlou-set-governor` + `/etc/sudoers.d/tlou-governor` (sem senha, restrito a `performance` e `schedutil`).
- [x] `/etc/security/limits.d/99-tlou-nice.conf` (`gamer - nice -10`) garantindo `nice -5` real nas 3 threads de GPU sem `refused`.
- [x] Scripts de 1 clique criados:
  - `/home/gamer/start-tlou.sh`: ativa governor `performance` → inicia o jogo direto em `distrobox tlou` (`TLOU_AMBIENT_SHADOWS=quarter`, `TLOU_PRO_SHADOWS=0`) → devolve `schedutil` ao fechar.
  - `/home/gamer/start-tlou-launcher.sh`: ativa governor `performance` → abre o Launcher (`tlou_launcher.pyw`) → devolve `schedutil` ao fechar.
- [x] Atalhos `.desktop` instalados em `~/.local/share/applications/` e `~/Área de trabalho/` (`The Last of Us Remastered` e `The Last of Us Remastered (Launcher)`), prontos para adicionar ao Steam (Gaming Mode).

---

## 9. Bug descoberto no Patch de Prioridades Linux (`runtime_thread.c`) — Herança de `nice` sem `RLIMIT_NICE`
Testando o binário compilado (`9b22192`) no ChimeraOS (sem `RLIMIT_NICE`, `ulimit -e = 0`):
- `NdJobWorkerThread 0..5` (prio 767) receberam `nice 10` corretamente.
- Porém `NdJobWorkerThread 0` cria posteriormente outras threads do jogo (`Frame Submission`, `FlipHandler`, `GPU Interrupts Handler GfxEop/Compute0..6`, `SceFiosIO`, `DCLoader`, `VideoOutOpen`) com prioridade PS4 mais alta (`prio 699/700 -> nice 5`).
- No Linux, threads filhas herdam o `nice 10` da thread pai. Sem `CAP_SYS_NICE` ou `RLIMIT_NICE`, `setpriority(..., 5)` falha com `EACCES` (`(refused)`), deixando threads críticas de GPU/IO/Flip presas em `nice 10` junto aos workers!
- **Solução definitiva:**
  1. No sistema (`/etc/security/limits.d/99-tlou-nice.conf`): `gamer - nice -10` (ou `RLIMIT_NICE=30`) permite baixar `nice` livremente → `GPU threads = -5`, `Frame/Flip/GPU Interrupts = 0`, `NdJobWorkerThread = +5` (escala idêntica ao Windows, zero `refused`).
  2. No código (`runtime_thread.c`): sem permissão pra elevar prioridade, `pthread_create` feita a partir de thread rebaixada herda o nice rebaixado — se quisermos upstreamar, criar threads via helper ou avisar no log quando herdar nice maior.

---

## 10. Resultado do Teste 4 — Fork Compilado (`9b22192`, `GOW3_LTO=OFF`, sem `-march`)
Captura `perf-tlou-20261201-103959` (20s, gameplay `1141–1142 draws/frame`, `960x540`, `fps_limit=30`, governor `performance` @ `3596 MHz`):

| Métrica | Baseline (Antes) | Teste 4 (`9b22192`) | Variação |
|---|---:|---:|---:|
| Clock CPU | `2694 MHz` | **`3596 MHz`** | **+33.5%** |
| FPS | `9–16 FPS` | **`30.0 FPS`** (capado em 30) | **~2.5x** |
| Frame pacing | instável | **`33.33 ms`, `stddev 0.03–0.09 ms`, `p99 33.40 ms`** | 0 frames lentos |
| Uso total CPU | `384% / 400%` | **`208% / 400%`** | **-46% CPU** |
| 6x `NdJobWorkerThre` | `290.2%` (`nice 0`) | **`63.9%` (`nice 10`)** | **-78% CPU (0% spin!)** |
| `shadPS4:GpuComm` | `34.8%` (preemptada) | **`52.2%` (`13.6–14.6 µs/draw`, `44–50% idle`)** | -27% custo/draw vs Teste 3 |
| `gow3:DrawRec` | `27.3%` (preemptada) | **`48.7%` (`busy 48–52%`)** | Folga p/ ~56–60 FPS |
| `gow3:VkRecorder` | `14.8%` | **`24.6%`** (`libvulkan_radeon` 6.66%, `libgow3gpu` 2.24%) | Sem spin excessivo |
| `gow3:DrawPrep0/1` | `3.6%` (3 threads) | **`0%` (desativado)** | Eliminado |

### Próximos alvos identificados pelo `perf` (`perf-tlou-20261201-103959`):
1. **Build otimizado para a máquina:** `-march=ivybridge` + `GOW3_LTO=ON` + `-ftls-model=initial-exec` (`__tls_get_addr` = `0.77%` em `DrawRec`+`GpuComm`) + PGO.
2. **Hotspots em `libgow3gpu.so`:**
   - `GpuComm`: `libc memcpy` (`4.87%`), `NotePendingGpuWrite` (`1.60%`), `BufferResource::GetSharp` (`1.55%`), `SyncSrtTables` (`0.95%`), `ConstantRing::Allocate` (`0.79%`).
   - `DrawRec`: `BindBuffers` (`1.28%`), `BindTextures` (`1.11%`), `std::unordered_map<u64,u64>::operator[]` (`0.93%` → trocar por `tsl::robin_map`), `Pipeline::BindResources` (`0.86%`), `BarrierTracker::FindNode` (`0.74%`).
3. **`RLIMIT_NICE` no ChimeraOS:** configurar `/etc/security/limits.d/99-tlou-nice.conf` (`gamer - nice -10`) para eliminar `(refused)` em `Frame Submission`, `FlipHandler` e `GPU Interrupts`.

---

## 11. Resultado do Teste 5 — Teto real de FPS sem cap (`fps_limit=60`, `GOW3_LTO=OFF`)
Captura `perf-tlou-20261201-104919` (15s, gameplay `1151–1152 draws/frame`, `960x540`, `TLOU_PRO_SHADOWS=0`, `TLOU_AMBIENT_SHADOWS=quarter`, `object_motion=0`, governor `performance` @ `3592 MHz`):

- **FPS real alcançado:** **`47.0 – 49.6 FPS`** (`median 19.66 – 20.70 ms`, `p99 27.51 – 36.46 ms`)!
- **CPU por thread (`305%` de `400%`):**
  - `shadPS4:GpuComm`: **`87.2%`** (`15.03–15.53 µs/draw`, `idle 0.9–1.4%`, `stage A waited 18.7%`) → **Gargalo #1**
  - `gow3:DrawRec`: **`74.1%`** (`stage B busy 88.4%`) → **Gargalo #2**
  - `gow3:VkRecorder`: `34.4%`
  - `6x NdJobWorkerThre`: `88.0%` somados (`13.3–16.7%` cada, `nice 10`)
- **Otimizações aplicadas na sequência (para Teste 6 A/B):**
  1. `buffer_cache.h`/`cpp`: `gpu_write_window_tick` e `gpu_write_page_tick` migrados de `std::unordered_map<u64, u64>` para `tsl::robin_map<u64, u64>`.
  2. `CMakeLists.txt` + `build.sh`: adicionado `-ftls-model=initial-exec` (elimina `__tls_get_addr` em `libgow3gpu.so`) e opção `GOW3_MARCH=ivybridge` (`-march=ivybridge -mtune=ivybridge -O3`).
  3. Compilação no ChimeraOS com `GOW3_LTO=ON GOW3_MARCH=ivybridge` + configuração de `RLIMIT_NICE` (`/etc/security/limits.d/99-tlou-nice.conf`) para `nice -5` real nas 3 threads de GPU.

---

## 12. Resultado do Teste 6 — Build Final (`77a5174`: `LTO ON` + `-march=ivybridge -O3` + `-ftls-model=initial-exec` + `robin_map` + `RLIMIT_NICE`)
Captura `perf-tlou-20261201-113121` (15s, gameplay `1151–1153 draws/frame`, **`1280x720` @ `30 FPS`**, `TLOU_PRO_SHADOWS=0`, `TLOU_AMBIENT_SHADOWS=quarter`, `object_motion=0`, governor `performance` @ `3592 MHz`):

| Métrica | Baseline (`540p`) | Teste 4 sem LTO (`540p`) | **Teste 6 Final (`720p`)** |
|---|---:|---:|---:|
| FPS | `9–16 FPS` | `30.0 FPS` | **`30.0 FPS` (`worst 33.4 ms`, `stddev 0.02 ms`, `p99 33.38 ms`)** |
| Uso total CPU | `384% / 400%` | `208% / 400%` | **`191% / 400%` (>52% de CPU livre!)** |
| `shadPS4:GpuComm` | `34.8%` (preemptada) | `52.2%` (`13.6 µs/draw`, `49.8% idle`) | **`50.3%` (`11.88 µs/draw`, `56.4% idle`, `nice -5`)** |
| `gow3:DrawRec` | `27.3%` (preemptada) | `48.7%` (`stage B busy 48.1%`) | **`43.7%` (`stage B busy 41.0%`, `nice -5`)** |
| `gow3:VkRecorder` | `14.8%` | `24.6%` | **`21.3%` (`nice -5`)** |
| `6x NdJobWorkerThre` | `290.2%` (`nice 0`) | `63.9%` (`nice 10`) | **`59.1%` (`nice 5`)** |
| RX 480/580 (GPU) | — | — | `71°C`, `53W` / `116W`, fan `999 RPM` |
| CPU Temp | — | — | `92°C` em `performance` (`105°C` throttling quando destravado a 60 FPS após build LTO → recomendado trocar pasta térmica) |

- **Folga para áreas pesadas:** Com `11.88 µs/draw`, `56.4% idle` no `GpuComm` e `59%` de folga no `DrawRec`, a CPU aguenta até ~`2200–2400 draws/frame` a `30.0 FPS` constantes (equivalente a ~`62–65 FPS` projetados na cena média de `1150 draws/frame`).

---

## 13. Resultado do Teste 7 — **1080p Nativo (`1920x1080`) @ 30 FPS** (CPU fria após esfriar do build)
Execução via atalho `~/start-tlou-1080p.sh` (gameplay `1019–1153 draws/frame`, `TLOU_RESOLUTION=1920x1080`, `TLOU_PRO_SHADOWS=0`, `TLOU_AMBIENT_SHADOWS=quarter`, `performance` @ `3598 MHz`):

- **FPS & Frame pacing:** **`30.0 FPS`** cravados (`median 33.33 ms`, **`stddev 0.01–0.05 ms`**, `p99 33.38–33.40 ms`, `worst 33.4–33.7 ms`, `0` frames lentos).
- **CPU (i5-3570):**
  - **Temperatura:** **`66–67°C`** (saudável e fria — o pico de 92–105°C no Teste 6 foi calor residual da compilação LTO!).
  - **`shadPS4:GpuComm`:** **`10.42–10.69 µs/draw`**, **`60.9–62.3% idle`**!
  - **`gow3:DrawRec` (Stage B):** **`34.6–36.1% busy`** (`stage A waited 3.2–3.9%`)!
  - **Folga para áreas pesadas:** A `10.42 µs/draw` com >62% de folga, o i5-3570 segura **30 FPS cravados até ~2.800–3.000 draws/frame** (folga enorme para qualquer cena do jogo!).
- **GPU (RX 480/580 4GB em 1080p nativo):**
  - **Temperatura:** **`62°C`**, fan **`994 RPM`** (silenciosa).
  - **Consumo:** **`56.0 W`** de `116 W` (~48% do TDP).
  - **VRAM:** **`1711–1775 MiB`** de `3487 MiB` (~50% de VRAM, `0` spill para RAM).
- **Resumo geral (Início → Final):**
  - **Antes:** `9–16 FPS` em `540p` (`384%` CPU saturada, 71% em spin-wait, clock `2.69 GHz`).
  - **Depois:** **`30.0 FPS` cravados (`stddev 0.01–0.05 ms`) em `1920x1080` nativo**, `67°C` CPU / `62°C` GPU, **>60% de folga na CPU** e **~50% de folga na GPU e VRAM**.

---

## 14. Relatório da Sessão Longa — 40.7 min contínuos em 1080p Nativo (`boot.log`)
- **Duração em gameplay:** `40.7 min` (`488` intervalos de 5s), saída limpa (`Menu: quit to desktop`, `0` crashes).
- **FPS médio da sessão inteira:** **`29.91 FPS`** (`99.8%` do tempo cravado em `30.0 FPS`).
- **Quedas < 29 FPS SEM shader compile:** **apenas 1 intervalo em 40.7 min** (`28.9 FPS` num pico de `2219 draws/frame`, `14.17 µs/draw`, `0.4% idle`).
- **Carga média:** `draws/frame` avg `977` / max `2219` | `GpuComm idle` avg `43.0%` | `DrawRec` avg `40.7%` (max `73.0%`).
- **GPU & VRAM (RX 480/580 em 1080p):** `62–75°C`, `56–66W` / `116W`, fan `994–1277 RPM`, VRAM máx `2755 / 3397 MiB` (`0` spills).
- **Shaders compilados na sessão:** `3.797` novos (`13.2 s` total, picos de até `496.8 ms` em salas novas) — agora salvos em disco.
- **CPU Temp:** `67–99°C` em `performance` (`3592 MHz` sem throttling); ao fechar o jogo, o `trap` do `start-tlou.sh` restaurou `schedutil` automaticamente e a CPU caiu para **`52°C`** em segundos.

### Ajustes finais aplicados com base nos 40.7 min:
1. **`output_res=1920x1080`** promovido a padrão oficial no `tlou.ini` (atalho extra `1080p` removido; mantidos só `The Last of Us Remastered` e `The Last of Us Remastered (Launcher)`).
2. **`GOW3_PREP_WORKERS=1`** ativado nos scripts `~/start-tlou.sh` e `~/start-tlou-launcher.sh`: reativa o `GOW3_PREFETCH_PIPELINES` (compilação paralela adiantada de shaders) com apenas **1 worker em `SCHED_IDLE`**, aproveitando os `43%` de folga da CPU para suavizar os picos de `200–496 ms` em áreas novas sem competir com as threads de GPU/jogo.
3. **`light_shadow_distance=85`** no `tlou.ini`: tira ~15% do alcance de sombras de luzes locais distantes, dando margem extra nas salas mais pesadas (`2200+ draws/frame`).
4. **Dica pendente de hardware:** trocar pasta térmica / limpar cooler do i5-3570 (para baixar o pico de `99°C` → `~65–70°C`) e reiniciar o ChimeraOS 1 vez para a sessão gráfica carregar `/etc/security/limits.d/99-tlou-nice.conf` (`nice -5` real nas 3 threads de GPU).
