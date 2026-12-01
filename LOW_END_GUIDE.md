# Low-End & Linux Optimization Guide / Guia de Otimização para PCs Fracos e Linux

> **Hardware de referência / Reference hardware:** Intel Core i5-3570 (Ivy Bridge, 4C/4T, 2012, no BMI1/LZCNT/MOVBE), 16 GB DDR3, AMD Radeon RX 480/580 4 GB (RADV), Linux (ChimeraOS + Distrobox).

---

## 🇧🇷 Português (BR)

### Resultados Medidos (i5-3570 4C/4T + RX 480 4GB)

| Métrica | Antes (Baseline `540p`) | Depois (Este Fork `1080p` nativo) |
|---|---:|---:|
| **Resolução** | `960x540` | **`1920x1080` nativo** |
| **FPS em gameplay** | `9–16 FPS` | **`30.0 FPS` cravados** (`29.91 FPS` médio em 40.7 min!) |
| **Frame pacing** | irregular | **`median 33.33 ms`, `stddev 0.01–0.05 ms`, `p99 33.38 ms`** |
| **Uso total da CPU** | `384% / 400%` (saturada) | **`191% / 400%` (>50% da CPU livre!)** |
| **`shadPS4:GpuComm`** | `18.96 µs/draw` | **`10.42–11.88 µs/draw`** (`56–62% idle`) |
| **`gow3:DrawRec` (Stage B)** | `60–79% busy` | **`35–41% busy`** |
| **6x `NdJobWorkerThread`** | `290%` (`71%` em spin ocioso) | **`59%`** (trabalho real, `0%` spin ocioso) |
| **Teto sem cap (540p)** | `~15 FPS` | **`47–49.6 FPS`** (antes do LTO/IvyBridge; **~60+ FPS** projetados com LTO) |
| **RX 480 4GB (1080p)** | — | `62–75°C`, `56–66W / 116W`, VRAM `1.7–2.75 GiB` (`0` spills) |

### O que este fork muda no código

1. **Prioridades de threads no Linux (`GOW3_GPU_THREAD_PRIORITY`, `GOW3_GUEST_PRIORITY`):**
   - Aplica `setpriority()` por TID nas threads críticas (`shadPS4:GpuComm`, `gow3:DrawRec`, `gow3:VkRecorder`) e nas threads do jogo (`NdJobWorkerThread`), evitando que 6 workers sufoquem as 3 threads de GPU em CPUs de 4 núcleos.
   - Com `RLIMIT_NICE` (`nice -10`): GPU em `nice -5`, sync/IO em `nice 0`, workers em `nice +5`.
   - Sem `RLIMIT_NICE`: GPU em `nice 0`, workers em `nice +10`.
2. **Redução de spin-waits para CPUs `<= 4` threads (`4C/4T`):**
   - `tools/probe_tlou.py` (`TLOU_JOB_SPINS`, padrão `16` em `<= 4` threads): reduz o loop de espera dos `NdJobWorkerThread` (`0xC87D71`: `cmp rax, 1000` → `cmp rax, 16`) antes de dormir na condition variable.
   - `vk_scheduler.cpp` e `vk_draw_pipe.h`: reduz o spin de espera de `gow3:VkRecorder` (`20 µs` → `0 µs`) e `gow3:DrawRec` (`50 µs` → `2 µs`) em CPUs `<= 4` threads.
   - `vk_draw_prep.cpp`: limita `DrawPreparation` a `1` worker `SCHED_IDLE` em `<= 4` threads (mantém `GOW3_PREFETCH_PIPELINES` ativo para compilar shaders em paralelo sem disputar núcleo).
3. **Otimizações gerais de CPU em `libgow3gpu.so` (ajudam qualquer PC):**
   - `buffer_cache.h`/`cpp`: `gpu_write_window_tick` e `gpu_write_page_tick` migrados de `std::unordered_map<u64, u64>` para `tsl::robin_map<u64, u64>` (eliminou `0.93%` em `DrawRec`).
   - `CMakeLists.txt`: `-ftls-model=initial-exec` no Linux (eliminou `0.77%` em `__tls_get_addr` em `DrawRec` + `GpuComm`).
   - `build.sh` / `CMakeLists.txt`: flag opcional `GOW3_MARCH` (ex.: `GOW3_MARCH=ivybridge` ou `GOW3_MARCH=native`) para gerar código otimizado com `-O3` para a CPU local.

### Passo a passo recomendado no Linux (PCs 4C/4T)

1. **Compilar otimizado para a sua CPU:**
   ```bash
   GOW3_LTO=ON GOW3_MARCH=native bash gow3_pc/build.sh
   ```
   *(Para Sandy/Ivy Bridge especificamente: `GOW3_MARCH=ivybridge` ou `native`.)*

2. **Liberar `RLIMIT_NICE` (para GPU em `nice -5` real sem `sudo` ao jogar):**
   ```bash
   echo "$USER - nice -10" | sudo tee /etc/security/limits.d/99-tlou-nice.conf
   ```
   *(Reinicie a sessão ou o PC uma vez para aplicar.)*

3. **Configurações ideais no Launcher / `tlou.ini`:**
   - **OBRIGATÓRIO em 4C/4T:** manter **`job_sleep: true`** no Launcher (desligar faz os 6 workers queimarem >70% da CPU em spin ocioso!).
   - Sombras base PS4: `pro_shadows: false`, `ambient_half: false` (`TLOU_PRO_SHADOWS=0 TLOU_AMBIENT_SHADOWS=quarter`).
   - No `tlou.ini`: `fps_limit=30`, `object_motion=0` (quando `upscaler=off`), `light_shadow_distance=85` (dá margem extra em salas escuras com 2000+ draws/frame).

4. **Governor da CPU em `performance` durante o jogo:**
   - Em CPUs Intel antigas (Sandy/Ivy Bridge), o `schedutil` pode deixar o clock 25–30% abaixo do turbo (`2.69 GHz` vs `3.60 GHz`). Ative `performance` ao jogar e restaure `schedutil` ao fechar:
   ```bash
   echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
   ```

---

## 🇺🇸 English

### Measured Results (Intel Core i5-3570 4C/4T + RX 480 4GB, Linux)

| Metric | Before (Baseline `540p`) | After (This Fork `1080p` native) |
|---|---:|---:|
| **Resolution** | `960x540` | **`1920x1080` native** |
| **Gameplay FPS** | `9–16 FPS` | **Locked `30.0 FPS`** (`29.91 FPS` avg over 40.7 min) |
| **Frame pacing** | erratic | **`median 33.33 ms`, `stddev 0.01–0.05 ms`, `p99 33.38 ms`** |
| **Total CPU usage** | `384% / 400%` (saturated) | **`191% / 400%` (>50% CPU headroom!)** |
| **`shadPS4:GpuComm`** | `18.96 µs/draw` | **`10.42–11.88 µs/draw`** (`56–62% idle`) |
| **`gow3:DrawRec` (Stage B)** | `60–79% busy` | **`35–41% busy`** |
| **6x `NdJobWorkerThread`** | `290%` (`71%` idle spinning) | **`59%`** (real game work, `0%` idle spin) |
| **Uncapped ceiling (540p)** | `~15 FPS` | **`47–49.6 FPS`** (pre-LTO; **~60+ FPS** projected with LTO) |
| **RX 480 4GB (1080p)** | — | `62–75°C`, `56–66W / 116W`, VRAM `1.7–2.75 GiB` (`0` spills) |

### Key Changes in This Fork

1. **Linux per-thread priorities (`GOW3_GPU_THREAD_PRIORITY`, `GOW3_GUEST_PRIORITY`):**
   - Applies per-TID `setpriority()` to `shadPS4:GpuComm`, `gow3:DrawRec`, `gow3:VkRecorder`, and guest threads (`NdJobWorkerThread`), preventing 6 guest workers from starving the 3 GPU threads on 4-core CPUs.
   - With `RLIMIT_NICE` allowing `-10`: GPU threads at `nice -5`, sync/IO at `nice 0`, workers at `nice +5`.
   - Without it: GPU threads at `nice 0`, guest workers at `nice +10`.
2. **4C/4T (`<= 4` hardware threads) spin-wait & worker tuning:**
   - `tools/probe_tlou.py` (`TLOU_JOB_SPINS`, default `16` on `<= 4` threads): lowers `NdJobWorkerThread` idle spin count before sleeping (`0xC87D71`: `1000` → `16`).
   - `vk_scheduler.cpp` & `vk_draw_pipe.h`: reduces `gow3:VkRecorder` spin (`20 µs` → `0 µs`) and `gow3:DrawRec` spin (`50 µs` → `2 µs`) on `<= 4` threads.
   - `vk_draw_prep.cpp`: keeps `1` `SCHED_IDLE` prep worker on `<= 4` threads so `GOW3_PREFETCH_PIPELINES` stays active for parallel shader pre-compilation without contending for cores.
3. **General CPU optimizations in `libgow3gpu.so` (benefits all CPUs):**
   - `buffer_cache.h`/`cpp`: switched `gpu_write_window_tick` and `gpu_write_page_tick` from `std::unordered_map<u64, u64>` to `tsl::robin_map<u64, u64>` (eliminated `0.93%` overhead in `DrawRec`).
   - `CMakeLists.txt`: `-ftls-model=initial-exec` on Linux (eliminated `0.77%` in `__tls_get_addr` across `DrawRec` and `GpuComm`).
   - `build.sh` / `CMakeLists.txt`: optional `GOW3_MARCH` flag (e.g. `GOW3_MARCH=native` or `ivybridge`) enabling `-march/-mtune` + `-O3` for local builds.

### Quick Linux Setup for 4-Core / Legacy CPUs

1. **Build locally with LTO + native architecture:**
   ```bash
   GOW3_LTO=ON GOW3_MARCH=native bash gow3_pc/build.sh
   ```
2. **Allow `nice -10` for your user (`RLIMIT_NICE`)** (log out / reboot once):
   ```bash
   echo "$USER - nice -10" | sudo tee /etc/security/limits.d/99-tlou-nice.conf
   ```
3. **Recommended settings:**
   - Keep **`job_sleep: true`** enabled in the launcher (critical on 4C/4T!).
   - Use base PS4 shadows (`pro_shadows: false`, `ambient_half: false`).
   - In `tlou.ini`: `fps_limit=30`, `object_motion=0` (when `upscaler=off`), `light_shadow_distance=85`.
   - Switch CPU governor to `performance` while playing (prevents Sandy/Ivy Bridge from sitting below turbo clock under `schedutil`).
