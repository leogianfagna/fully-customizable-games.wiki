# Votação de eventos

O MegaEvents pode abrir uma votação no chat para decidir qual evento será iniciado e, em seguida, qual mapa esse evento usará.

## Visão geral

O fluxo tem duas fases principais e uma fase opcional:

1. Votação do evento: jogadores votam em opções escolhidas a partir do `event_pool` do horário.
2. Votação do mapa: jogadores votam apenas em mapas permitidos para o evento vencedor.
3. Chamada para o evento: opcionalmente executa comandos no lobby enquanto o servidor de eventos já inicia a preparação.

Quando a votação termina, o servidor de votação publica o resultado para o servidor de eventos. O servidor de eventos valida novamente `gameId`, `mapId`, permissão do mapa para o evento, assinatura da mensagem e se não há outro evento ativo antes de iniciar:

```bash
/megae start <game> <map>
```

## Arquivos

- `voting.yml`: configuração da votação, horários e Redis.
- `messages.yml`: mensagens da votação na seção `vote`.
- `allowed_commands.yml`: inclui `/megae`, que também cobre `/megae vote <número>` durante contextos de evento quando necessário.

## Papéis dos servidores

Configure `voting.role` em cada servidor:

- `vote-server`: abre votações, recebe votos e publica o resultado.
- `event-server`: recebe o resultado e inicia o evento.
- `both`: útil para testes ou setups pequenos em que a votação e o evento acontecem no mesmo servidor.

Em produção com votação em um servidor e evento em outro, use:

```yml
voting:
  enabled: true
  role: vote-server
  server_id: lobby-1
  event_server_id: events-1
  scheduler_timezone: America/Sao_Paulo
```

No servidor de eventos:

```yml
voting:
  enabled: true
  role: event-server
  server_id: events-1
  event_server_id: events-1
  scheduler_timezone: America/Sao_Paulo
```

## Timezone do scheduler

Os horários em `schedules.*.times` são interpretados pelo timezone configurado em `voting.scheduler_timezone`, não pelo timezone da máquina:

```yml
voting:
  scheduler_timezone: America/Sao_Paulo
```

Use ids válidos de `ZoneId`, como `America/Sao_Paulo`, `UTC`, `America/New_York` ou `Europe/Lisbon`. Se o valor for inválido, o plugin registra aviso no console e usa `America/Sao_Paulo` como fallback.

Configs antigas com `voting.timezone` continuam funcionando, mas `voting.scheduler_timezone` é a opção recomendada.

## Redis

Redis é usado para:

- publicar o resultado da votação;
- receber confirmação do servidor de eventos;
- criar lock por horário para evitar votação duplicada;
- marcar `voteId` como processado para evitar replay/duplicidade.

Configure os mesmos canais e `shared_secret` nos dois servidores:

```yml
redis:
  enabled: true
  host: 127.0.0.1
  port: 6379
  username: ""
  password: ""
  database: 0
  connect_timeout_ms: 3000
  read_timeout_ms: 3000
  key_prefix: megaevents
  command_channel: megaevents:commands
  ack_channel: megaevents:acks
  shared_secret: "troque-este-segredo"
  lock_ttl_seconds: 90
  processed_ttl_seconds: 600
  publish_retries: 5
  retry_delay_ticks: 40
```

`shared_secret` assina mensagens com HMAC-SHA256. Use um valor forte, com pelo menos 24 caracteres, diferente do placeholder e igual em todos os servidores do cluster. Se Redis estiver habilitado com segredo vazio, curto ou padrão, a votação não sobe.

## Schedules

Cada schedule define horários e quais eventos podem aparecer naquele horário:

```yml
voting:
  schedules:
    noite:
      enabled: true
      days: [MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY]
      times:
        - "19:00"
        - "21:00"
      event_options: 4
      online_players_required: 0
      event_pool:
        - deathmatch
        - teams_deathmatch
        - splegg
        - quake
```

O plugin só coloca na votação eventos que:

- existem em `games/*.yml`;
- têm pelo menos um mapa válido configurado em `maps_by_event`.

`online_players_required` é opcional e pode ser definido por schedule. Quando for maior que `0`, a votação só inicia se o servidor tiver pelo menos essa quantidade de jogadores online no momento do disparo. Se a quantidade for menor, nada é enviado aos jogadores e o console registra que o scheduler não iniciou, incluindo quantos jogadores estavam online. Quando a chave não existe, o valor padrão é `0`.

## Chamada para o evento

`call_to_event` permite executar comandos no servidor de votação depois que a votação de mapa termina, em paralelo ao início/preparação do evento no servidor de eventos. A duração fica em `voting.durations.call_to_event_seconds`.

```yml
voting:
  reminder_seconds: [30, 15, 5]
  durations:
    event_vote_seconds: 120
    map_vote_seconds: 120
    call_to_event_seconds: 30

  call_to_event:
    enabled: true
    commands:
      - 'say Evento {game} no mapa {map} inicia em {seconds}s.'
      - 'sendall eventos'
```

Os comandos são executados pelo console uma vez ao entrar na fase de chamada e novamente quando faltarem os segundos configurados em `reminder_seconds` que couberem dentro da duração. Com o exemplo acima, os comandos rodam quando faltam 30s, 15s e 5s.

`commands` também aceita um único comando:

```yml
call_to_event:
  enabled: true
  commands: 'say Entre no servidor de eventos: {game} / {map}'
```

Placeholders disponíveis: `{game}`, `{game_id}`, `{map}`, `{map_id}` e `{seconds}`.

## Mapas permitidos por evento

Nem todo mapa serve para todo modo. Configure isso em `maps_by_event`:

```yml
voting:
  vote_cooldown_seconds: 2
  map_options: 4
  maps_by_event:
    deathmatch:
      - arena1
      - arena2
    splegg:
      - splegg_ice
      - splegg_sand
    soccer:
      - soccer_default
```

O servidor de eventos valida essa lista novamente antes de iniciar. Mesmo que alguém publique uma mensagem Redis falsa ou antiga, o evento não inicia se o mapa não for permitido para aquele jogo.

`vote_cooldown_seconds` limita cliques/comandos repetidos por jogador. Use `0` para desativar.

## Comandos

Jogadores:

```bash
/megae vote <número>
```

As linhas de opção no chat também são clicáveis e executam o mesmo comando.

Administradores:

```bash
/megae vote start <schedule>
/megae vote cancel
/megae vote status
```

Também é possível iniciar o evento manualmente com mapa específico:

```bash
/megae start <game> <map>
```

## Segurança e prevenção de falhas

O fluxo foi implementado com validação dupla:

- o servidor de votação só oferece eventos e mapas existentes;
- o servidor de eventos valida tudo novamente antes de iniciar.

Proteções incluídas:

- jogadores votam por número, nunca enviam `gameId` ou `mapId` livre;
- um jogador tem 1 voto por fase e pode trocar até o fim;
- empate é resolvido aleatoriamente entre empatados e registrado no log;
- mensagens Redis são assinadas com HMAC-SHA256;
- mensagens antigas são rejeitadas por idade;
- `voteId` processado fica marcado com TTL para evitar replay;
- schedule usa lock Redis para evitar duas votações iguais no mesmo horário;
- servidor de votação tenta republicar o resultado até receber ACK ou acabar `publish_retries`;
- servidor de eventos rejeita se já houver evento ativo ou em preparação.

## Comportamento em falhas

- Redis desabilitado em `vote-server`: a votação não consegue enviar resultado para outro servidor.
- Redis fora do ar: o plugin registra aviso no console e tenta reconectar.
- Servidor de eventos não confirma: o lobby avisa que não houve confirmação após as tentativas.
- Mapa inválido/removido: votação cancela antes do dispatch ou o servidor de eventos rejeita.
- Evento ativo no servidor de eventos: o resultado é rejeitado e nenhum novo evento é iniciado.

## Observações operacionais

- Use o mesmo `voting.maps_by_event` no servidor de votação e no servidor de eventos.
- Use ids normalizados iguais aos nomes dos arquivos em `games/*.yml` e `maps/*.yml`.
- Em setups com múltiplos lobbies, todos podem ter `role: vote-server`, desde que compartilhem Redis; o lock evita duplicidade por horário.
- Para testar localmente sem Redis, use `role: both` e `redis.enabled: false`.