# Settings de mapa

Cada arquivo em `maps/*.yml` pode ter um bloco `settings`. Ele é opcional e pode ficar vazio:

```yml
settings: {}
```

Quando um mapa for usado por um evento que depende de settings próprias, essas chaves passam a ser obrigatórias. Se faltar alguma, o evento não inicia e o log informa o mapa, o jogo e as settings ausentes.

## Respawns de time

`respawns.teams` é uma lista por ordem. O comando `/megae map <mapa> teams` adiciona sua posição no fim da lista e não permite passar de 4 entradas, porque nenhum modo atual usa mais do que quatro spawns de time.

Ordem usada pelos eventos:

| Evento | Ordem em `respawns.teams` |
| --- | --- |
| `BOMBLOBBERS` | 1º RED, 2º BLUE |
| `SOCCER` | 1º RED, 2º BLUE |
| `MINIWALLS` | 1º GREEN, 2º YELLOW, 3º BLUE, 4º RED |

`TEAMS_DEATHMATCH` não usa `respawns.teams`; ele usa `respawns.solo` como pontos aleatórios de arena.

## Arenas de DUELS

`DUELS` usa um unico mapa em `games/*.yml` e as arenas paralelas ficam dentro do proprio arquivo do mapa em `duel_arenas`.

Cada arena tem `id`, `team_a` e `team_b`. Cada lado precisa de pelo menos 1 spawn. Se houver menos spawns que jogadores no time, os jogadores daquele lado reutilizam os pontos em rotacao.

```yml
duel_arenas:
  - id: a
    team_a:
      - world: world
        x: 600.5
        y: 65.0
        z: 600.5
        yaw: 90.0
        pitch: 0.0
    team_b:
      - world: world
        x: 620.5
        y: 65.0
        z: 600.5
        yaw: -90.0
        pitch: 0.0
```

Use `/megae map <mapa> duel_a_a` para adicionar um spawn no lado A da arena `a`, e `/megae map <mapa> duel_a_b` para o lado B. Troque `a` pelo id da arena desejada, como `duel_b_a` ou `duel_final_b`.

O campo `center` usa o mesmo formato de `spectator_spawn` e serve como ponto central para eventos que precisam de uma referência global:

```yml
center:
  world: world
  x: 105.5
  y: 66.0
  z: 105.5
  yaw: 0.0
  pitch: 0.0
```

## Borda segura

A borda segura é opcional por mapa e usa `center` como referência. Ela não cria parede física: participantes vivos fora do raio recebem dano por segundo. Espectadores e jogadores eliminados em modo espectador não são afetados.

Para permitir que um jogo ignore a borda mesmo em mapas configurados, use `border_enabled: true` no arquivo do jogo.

```yml
settings:
  border_enabled: true
  border_shape: CIRCLE
  border_start_radius: 80
  border_end_radius: 20
  border_start_after_seconds: 60
  border_shrink_seconds: 180
  border_damage_per_second: 2.0
  border_warning_distance: 8
```

| Setting | Tipo | Descrição |
| --- | --- | --- |
| `border_enabled` | boolean | Liga/desliga a borda segura neste mapa. |
| `border_shape` | string | Formato da borda. Atualmente aceita `CIRCLE`. |
| `border_start_radius` | double | Raio inicial a partir de `center`. |
| `border_end_radius` | double | Raio final após o encolhimento. |
| `border_start_after_seconds` | int | Tempo de partida antes da borda começar a encolher. |
| `border_shrink_seconds` | int | Duração do encolhimento do raio inicial até o final. |
| `border_damage_per_second` | double | Dano aplicado por segundo em participantes vivos fora da área. |
| `border_warning_distance` | double | Distância da borda em que o jogador começa a receber aviso. |

## MOB_HUNT

| Setting | Tipo | Descrição |
| --- | --- | --- |
| `spawn_radius` | double | Raio horizontal a partir de `center` para nascimento dos mobs. |

> Dica de setup: use `/megae map <mapa> center` para marcar o centro e preencha `settings.spawn_radius` manualmente.

## BLOCK_PARTY

| Setting | Tipo | Descrição |
| --- | --- | --- |
| `world` | string | Mundo da plataforma. |
| `platform_min_x` | int | Menor X da plataforma. |
| `platform_max_x` | int | Maior X da plataforma. |
| `platform_y` | int | Altura da plataforma. |
| `platform_min_z` | int | Menor Z da plataforma. |
| `platform_max_z` | int | Maior Z da plataforma. |

> Dica de setup: use `/megae map <mapa> center` como referência visual e preencha `world` e `platform_*` manualmente.

## BOMBLOBBERS

As áreas abaixo definem onde explosões podem quebrar blocos para cada time. O Y não é configurado: qualquer altura dentro do retângulo X/Z conta.

Se a arena estiver protegida por WorldGuard, a region precisa permitir TNT para que o BombLobbers quebre blocos:

```txt
/rg flag <region> tnt allow
```

Evite `block-break deny` na área quebrável da arena; essa flag pode impedir que a TNT remova blocos mesmo quando a lógica do jogo permitir a explosão.

| Setting | Tipo | Descrição |
| --- | --- | --- |
| `world` | string | Mundo das áreas. |
| `red_area_x1` | double | Primeiro X da área RED. |
| `red_area_z1` | double | Primeiro Z da área RED. |
| `red_area_x2` | double | Segundo X da área RED. |
| `red_area_z2` | double | Segundo Z da área RED. |
| `blue_area_x1` | double | Primeiro X da área BLUE. |
| `blue_area_z1` | double | Primeiro Z da área BLUE. |
| `blue_area_x2` | double | Segundo X da área BLUE. |
| `blue_area_z2` | double | Segundo Z da área BLUE. |

> Dica de setup: use `/megae map <mapa> red_area_p1`, `/megae map <mapa> red_area_p2`, `/megae map <mapa> blue_area_p1` e `/megae map <mapa> blue_area_p2`.

## MINIWALLS

| Setting | Tipo | Descrição |
| --- | --- | --- |
| `world` | string | Mundo usado por todos os withers. |
| `wither_protection_radius` | double | Raio de proteção em volta de cada wither. |
| `green_wither_x` | double | X do wither GREEN. |
| `green_wither_y` | double | Y do wither GREEN. |
| `green_wither_z` | double | Z do wither GREEN. |
| `green_wither_yaw` | double | Yaw do wither GREEN. Opcional. |
| `green_wither_pitch` | double | Pitch do wither GREEN. Opcional. |
| `yellow_wither_x` | double | X do wither YELLOW. |
| `yellow_wither_y` | double | Y do wither YELLOW. |
| `yellow_wither_z` | double | Z do wither YELLOW. |
| `yellow_wither_yaw` | double | Yaw do wither YELLOW. Opcional. |
| `yellow_wither_pitch` | double | Pitch do wither YELLOW. Opcional. |
| `blue_wither_x` | double | X do wither BLUE. |
| `blue_wither_y` | double | Y do wither BLUE. |
| `blue_wither_z` | double | Z do wither BLUE. |
| `blue_wither_yaw` | double | Yaw do wither BLUE. Opcional. |
| `blue_wither_pitch` | double | Pitch do wither BLUE. Opcional. |
| `red_wither_x` | double | X do wither RED. |
| `red_wither_y` | double | Y do wither RED. |
| `red_wither_z` | double | Z do wither RED. |
| `red_wither_yaw` | double | Yaw do wither RED. Opcional. |
| `red_wither_pitch` | double | Pitch do wither RED. Opcional. |

> Dica de setup: use `/megae map <mapa> red_whiter`, `/megae map <mapa> green_whiter`, `/megae map <mapa> blue_whiter` e `/megae map <mapa> yellow_whiter`. Preencha `wither_protection_radius` manualmente.

## SOCCER

| Setting | Tipo | Descrição |
| --- | --- | --- |
| `world` | string | Mundo do campo, da bola e dos gols. |
| `ball_x` | double | X inicial da bola. |
| `ball_y` | double | Y inicial da bola. |
| `ball_z` | double | Z inicial da bola. |
| `ball_size` | int | Tamanho do slime usado como bola. |
| `red_goal_x1` | double | Primeiro X do gol RED. |
| `red_goal_y1` | double | Primeiro Y do gol RED. |
| `red_goal_z1` | double | Primeiro Z do gol RED. |
| `red_goal_x2` | double | Segundo X do gol RED. |
| `red_goal_y2` | double | Segundo Y do gol RED. |
| `red_goal_z2` | double | Segundo Z do gol RED. |
| `blue_goal_x1` | double | Primeiro X do gol BLUE. |
| `blue_goal_y1` | double | Primeiro Y do gol BLUE. |
| `blue_goal_z1` | double | Primeiro Z do gol BLUE. |
| `blue_goal_x2` | double | Segundo X do gol BLUE. |
| `blue_goal_y2` | double | Segundo Y do gol BLUE. |
| `blue_goal_z2` | double | Segundo Z do gol BLUE. |

> Dica de setup: use `/megae map <mapa> red_goal_p1`, `/megae map <mapa> red_goal_p2`, `/megae map <mapa> blue_goal_p1` e `/megae map <mapa> blue_goal_p2`. Preencha `ball_*` manualmente.

## SPLEGG

| Setting | Tipo | Descrição |
| --- | --- | --- |
| `min_break_x` | int | Menor X que pode ser quebrado. |
| `max_break_x` | int | Maior X que pode ser quebrado. |
| `min_break_y` | int | Menor Y que pode ser quebrado. |
| `max_break_y` | int | Maior Y que pode ser quebrado. |
| `min_break_z` | int | Menor Z que pode ser quebrado. |
| `max_break_z` | int | Maior Z que pode ser quebrado. |

> Dica de setup: use `/megae map <mapa> min_break` e `/megae map <mapa> max_break`.
