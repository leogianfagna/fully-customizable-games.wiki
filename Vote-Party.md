Vote Party counts external server-list votes and starts a configured event when the configured vote target is reached.

This is separate from the chat voting system in `voting.yml`. Chat voting lets players choose the next event and map with `/fce vote`; Vote Party listens to **real votes received from voting plugins** such as NuVotifier or VotingPlugin.

Vote Party is configured in `game_config.yml`, enable in `vote_party.enabled`.

## Required Plugins

Vote Party needs one backend vote plugin on the server where the vote event is fired:

- NuVotifier, preferred. Fully customized events listens to NuVotifier's Bukkit `VotifierEvent`.
- VotingPlugin, fallback. If NuVotifier's event class is not available, Fully customized events listens to VotingPlugin's `PlayerVoteEvent`.

You do not need PlaceholderAPI for Vote Party to count votes. PlaceholderAPI is only needed if you want to use `%fce_vote_party_progress%` and related placeholders in other plugins.

## How Votes Are Counted

Each received vote adds 1 point. You can double the points if the player has the proper permission (default `fce.voteparty.double`).

When the total reaches `votes_required`, the counter resets to `0` and Fully customized events tries to start:

```text
/fce start <event> <map>
```

internally through the normal event preparation flow.

If another event or lobby is already active, the Vote Party broadcast uses the failure message and the configured commands do not run.

## Discord Webhook

Vote Party can send its own Discord webhook when the configured event starts successfully. Configure it in `webhooks.yml`.

Available placeholders: `{game}`, `{game_id}`, `{map}`, `{map_id}`, `{message}`, `{player}`, `{points}`, `{required}`, `{current}`, `{progress}`.
