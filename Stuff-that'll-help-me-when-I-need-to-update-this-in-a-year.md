# Start up development frontend
-  Ran into an issue with OpenSSL compatibility and needed to downgrade Node to 16: https://stackoverflow.com/questions/69665222/node-js-17-0-1-gatsby-error-digital-envelope-routinesunsupported-err-os/71015360#71015360

```bash
cd frontend
npm install
npm run start
```

# Start up development backend
- Ran into issues trying to use Elixir 1.13, sticking to 1.11 used before seems to be fine.

```bash
cd backend
mix deps.get
mix ecto.create
mix phx.server 
```

# PM2 Info

- We don't use this anymore since I've dockerized the backend. Keeping this here for posterity.

```
ubuntu@ip-172-26-0-79:/$ pm2 info phoenix
 Describing process with id 0 - name phoenix
┌───────────────────┬──────────────────────────────────────────┐
│ status            │ online                                   │
│ name              │ phoenix                                  │
│ namespace         │ default                                  │
│ version           │ N/A                                      │
│ restarts          │ 194                                      │
│ uptime            │ 10M                                      │
│ script path       │ /bin/bash                                │
│ script args       │ -c MIX_ENV=prod mix phx.server           │
│ error log path    │ /home/ubuntu/.pm2/logs/phoenix-error.log │
│ out log path      │ /home/ubuntu/.pm2/logs/phoenix-out.log   │
│ pid path          │ /home/ubuntu/.pm2/pids/phoenix-0.pid     │
│ interpreter       │ none                                     │
│ interpreter args  │ N/A                                      │
│ script id         │ 0                                        │
│ exec cwd          │ /home/ubuntu/FunctionalVote/backend      │
│ exec mode         │ fork_mode                                │
│ node.js version   │ N/A                                      │
│ node env          │ N/A                                      │
│ watch & reload    │ X                                        │
│ unstable restarts │ 0                                        │
│ created at        │ 2020-04-26T21:44:34.865Z                 │
└───────────────────┴──────────────────────────────────────────┘
```