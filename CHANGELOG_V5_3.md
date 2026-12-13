# NEXUS Mapper 5.3 — correções

## Erro de compilação (build do GitHub falhava)
- `AimController` chamava `VistaMath.step(..., float[] out)`, que não existia. Adicionada a sobrecarga (a versão antiga continua funcionando).
- Workflows usavam versões de actions inexistentes (checkout@v7, setup-java@v5, setup-gradle@v6, upload-artifact@v7). Trocadas por v4.

## Mira / sensibilidade irregular depois de soltar e prender a seta
- O `OverlayService` não usava o `AimController`: tinha uma mira própria que **descartava o movimento** quando o dedo virtual chegava na borda. Agora usa o `AimController` (que já tinha testes).
- Eventos do mouse agrupados (histórico do Android) perdiam movimento: só o último ponto era lido. Agora todos são somados.
- Movimento acumulado e enviado a cada 4 ms (antes: uma injeção por evento, até 1000 por segundo).
- Perda de captura/foco levanta o dedo virtual (`onPointerCaptureChange` / `onWindowFocusChanged`).

## Travamentos e fechamento do app
- Injeção de toques (Binder bloqueante) saiu da thread principal; agora roda em thread própria, em ordem.
- `ShizukuEngine`: `exec`, `add` e `disconnect` disputavam a mesma trava (até 8 s) e podiam travar a thread principal. Travas separadas.
- `OverlayService` e `HudService` não chamavam `startForeground` se já estivessem ligados → crash ao iniciar duas vezes. Corrigido.
- `onDestroy` do serviço agora solta todos os dedos virtuais antes de encerrar.
- `MainActivity`: estado "erro" da injeção ficava preso; agora tenta de novo. Ouve o Shizuku ligar/desligar. Não derruba o shell se HUD/mapeamento estiverem ativos.
- Manifest: `queries` com categoria LAUNCHER (abrir o jogo escolhido).

## Permissões via Shizuku
- Botão **Conceder tudo** (Configurações): sobreposição, notificações e isenção de bateria via shell do Shizuku. Só para o pacote do NEXUS (lista segura).

## Não validado
Sem Android SDK neste ambiente: não compilei nem testei em aparelho. O GitHub Actions roda `testDebugUnitTest` e `assembleDebug`.
- Interface: tela inicial com os 6 cartões do layout oficial; cartão 'Gráficos e tela' em Desempenho (resolução, DPI, mostrar toques, limpar cache, via Shizuku).

## Recursos novos (mouse)
- **Sensibilidade alternada** (X/Y próprios) por tecla ou botão do mouse, modo segurar ou clicar.
- **Taxa máxima do mouse** (125/250/500 Hz ou sem limite): limita quantos movimentos por segundo viram toque.
- **Marcador da mira** (ponto, cruz, anel, completo) e tamanho.
- **Tecla para redefinir a visão**: solta o dedo virtual e recomeça do centro.
- **Engrenagem em cada componente** no editor do jogo (além dos dois toques).
- Os ajustes ficam no perfil e entram na exportação, importação e backup.
