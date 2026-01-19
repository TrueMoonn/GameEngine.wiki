# AutoNetworking Guide (AutoClient & AutoServer)

> Quick reference to integrate the automatic networking helpers in TrueEngine.

## What AutoClient / AutoServer do
- AutoServer reads from your ECS Registry, builds network messages (players, enemies, projectiles, infos) and broadcasts them on a schedule.
- AutoClient receives those messages, updates/creates ECS entities, and handles connection/login/lobby/game lifecycle.
- Game logic (movement, AI, combat) stays in your systems; AutoClient/AutoServer only handle synchronization and inputs.

## Prerequisites
- A running ECS `Registry`.
- A `SignalManager` on the server side (for emitting `"network_input"`).
- Network protocol configured (`UDP` default; `TCP` optional).
- Generated protocol messages available via `Network/generated_messages.hpp`.
- The engine’s `GameClient` / `GameServer` base classes linked.

## High-level flow
1) Server: create `AutoServer` with `registry`, `signals`, `port`, and protocol.
2) Client: create `AutoClient` with `registry` and protocol.
3) Client connects and sends LOGIN (username).
4) Server assigns `player_id`, replies LOGGED_IN.
5) Server periodically sends PLAYERS_STATES, ENEMIES_STATES, PROJECTILES_POS, PLAYERS_INFO, ENEMIES_INFO.
6) Client updates ECS, calls discovery callbacks to let you create entities.
7) Client sends CLIENT_INPUTS; server emits `"network_input"` and optional callback.
8) Lobby/game lifecycle packets flow as needed.

## Minimal server setup (pseudo-code)
```
ECS::Registry registry;
te::SignalManager signals;
net::AutoServer server(registry, signals, /*port*/ 4242, "UDP");

// Optional frequencies (seconds)
server.setPlayersStateFrequency(1.f/60.f);
server.setEnemiesStateFrequency(1.f/30.f);
server.setProjectilesFrequency(1.f/60.f);
server.setPlayersInfoFrequency(1.f/10.f);
server.setEnemiesInfoFrequency(1.f/10.f);

// Callbacks
server.onPlayerLogin([](uint32_t id, const std::string& user) {
    // Spawn player entity in ECS and map id -> entity
});
server.onPlayerLogout([](uint32_t id) {
    // Despawn player entity
});
signals.sub<uint32_t, te::Keys>("network_input", [](uint32_t id, const te::Keys& keys) {
    // Apply inputs to your player entity
});

// Game loop
while (running) {
    float dt = frameDelta();
    server.update(dt);
}
```

## Minimal client setup (pseudo-code)
```
ECS::Registry registry;
net::AutoClient client(registry, "UDP");

// Discovery callbacks: create ECS entities when first seen
client.on_player_discovered = [&](uint32_t pid, float x, float y) {
    uint32_t entity = registry.spawnEntity();
    // add Position2(x,y), Health, Team("player"), etc.
    client.player_id_to_entity[pid] = entity;
};
client.on_enemy_discovered = [&](uint32_t eid, float x, float y) {
    uint32_t entity = registry.spawnEntity();
    // add Position2/Health/Team("enemy")
    client.enemy_id_to_entity[eid] = entity;
};
client.on_projectile_discovered = [&](uint32_t proj, float x, float y, uint8_t type) {
    uint32_t entity = registry.spawnEntity();
    // add Position2(x,y), set type in your components
    client.projectile_id_to_entity[proj] = entity;
};

// Lifecycle callbacks
client.on_connected   = [](){ /* UI: connected */ };
client.on_logged_in   = [](uint32_t id){ /* store local id */ };
client.on_lobby_created = [](const std::string& code){ /* show code */ };
client.on_joined_lobby  = [](){ /* update UI */ };
client.on_game_starting = [](){ /* transition */ };
client.on_game_end      = [](){ /* wrap up */ };
client.on_new_wave      = [](uint32_t wave){ /* display wave */ };
client.on_player_dead   = [](){ /* handle death */ };

// Connect & login
client.connectAndLogin("127.0.0.1", 4242, "PlayerName");

// Game loop
while (running) {
    float dt = frameDelta();
    client.update(dt);

    // Send inputs each frame
    te::Keys keys = pollKeys();
    client.sendInputs(keys);
}
```

## Lobby and admin controls (client)
- `createLobby()` → server replies LOBBY_CREATED with a 6-char code.
- `joinLobby(code)` → joins existing lobby.
- `leaveLobby()` → exit current lobby.
- `startGame()` / `pauseGame()` → admin-only control signals.

## Manual server events
- `sendNewWave(wave_id)`  
- `sendGameDuration(duration)`  
- `sendGameLevel(level)`  
- `sendGameEnd()`  
- `sendPlayerDead(player_id)`

## Default timings (AutoServer constructor)
- PLAYERS_STATES: 1/60 s
- ENEMIES_STATES: 1/30 s
- PROJECTILES_POS: 1/60 s
- PLAYERS_INFO: 1/10 s
- ENEMIES_INFO: 1/10 s

## Data expectations (ECS components)
- Players: `addon::intact::Player`, `addon::physic::Position2`, `addon::eSpec::Health`, `addon::eSpec::Team("player")`.
- Enemies: `addon::physic::Position2`, `addon::eSpec::Health`, `addon::eSpec::Team` (non-player).
- Projectiles: `addon::physic::Position2`, `addon::eSpec::Team("ally" by default in code)`.
- You manage creation/destruction via callbacks; AutoServer/AutoClient skip if components are missing.

## Signals and inputs (server)
- Incoming `CLIENT_INPUTS` is emitted as `"network_input"` with `(player_id, te::Keys)`.
- Optionally add `onClientInputs` to run extra logic.

## Connection and identity
- Server assigns incremental `player_id` starting at 2.
- Client stores `my_player_id` after LOGGED_IN.
- Duplicate usernames are rejected (USERNAME_ALREADY_TAKEN).

## Reliability notes
- Default protocol in constructors is `"UDP"`. Switch to `"TCP"` if you need reliability without your own resend/ack layer.
- Ensure your protocol.json matches the generated messages and network stack.

## Debugging tips
- Monitor server console: AutoServer logs LOGIN/LOBBY events and periodic update counts (every 60 updates).
- If entities are not appearing client-side, verify discovery callbacks register entities and map ids.
- If ECS access throws, ensure required components are registered and entity indices are valid.
- For latency checks, handle PING/PONG (client receives 7 → handlePong; server responds to 6).

## Cleanup
- `AutoClient::logoutAndDisconnect()` to gracefully notify server and close socket.
- On server, `handleLogout` removes the player entity and broadcasts LOGGED_OUT.

## Quick checklist
- [ ] Instantiate AutoServer with registry + signals; set frequencies if needed.
- [ ] Wire server callbacks: login, logout, lobby, game start, inputs.
- [ ] Instantiate AutoClient with registry; wire discovery callbacks to spawn ECS entities.
- [ ] Implement input capture and call `sendInputs` every frame when logged in.
- [ ] Drive both `update(delta_time)` each frame.
- [ ] Use lobby helpers and admin controls as required.
- [ ] Optionally emit manual events (wave, duration, level, end, death).

Happy syncing!