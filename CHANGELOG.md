
ChangeLog
=========

0.9.12 (2026-12-21)
-------------------

- FEATURE [code, docs]: add backend `-t/--ttl <seconds>` option for the caching lifetime of resources in frontend and clients
- IMPROVEMENT [code]: demote per-message MQTT+ log records from info to debug in frontend and backend to reduce logging noise
- IMPROVEMENT [code]: log env overrides of config sub-sections not defined at all as info instead of warning in orchestrator
- BUGFIX [code]: re-fetch refreshed resources in the background in frontend and skip initial watcher events in backend, to avoid timeouts and broker flooding
- CLEANUP [infr]: build only the `junction` image in the `package` target, no longer the HAProxy and Mosquitto images

0.9.11 (2026-12-21)
-------------------

- IMPROVEMENT [code]: **BREAKING**: bind the stats/metrics listener of proxy instance N to port 6645+N (router keeps 6644)
- IMPROVEMENT [code]: **BREAKING**: drop `Access-Control-Allow-Credentials` from the origin-reflecting proxy CORS headers
- IMPROVEMENT [code]: write broker configs (with bridge password) as 0600 and ignore inherited props in env overrides
- IMPROVEMENT [code]: verify TLS of Docker source downloads, slim image layers, cap Mosquitto payload logging
- BUGFIX [code]: use `topic` instead of `pattern` for the response write rules of the broker ACLs
- BUGFIX [code]: enable HAProxy `chroot auto` in orchestrator-generated configs when running as root
- BUGFIX [code]: prefer extension-based MIME type over generic `application/xml` (e.g. SVG) in backend
- BUGFIX [code]: fix Let's Encrypt orders for `@certd/acme-client` 1.48 (client logger, challenge contract)
- BUGFIX [code]: activate renewed certificates by committing them over a separate HAProxy admin socket connection
- BUGFIX [code]: honor backend `-e/--exclude` globs, which chokidar 6 no longer matches as plain strings
- BUGFIX [code]: decode MQTT URL credentials, log backend MQTT+ warnings, fix listen URL default ports
- BUGFIX [code]: compare `If-Modified-Since` in whole seconds, so the frontend actually answers 304
- BUGFIX [code]: release MQTT clients, listeners, HTTP port, watcher, and pino workers on failed start/stop
- BUGFIX [code]: let orchestrator survive child spawn errors and signal-killed children, and await renewals
- BUGFIX [code]: make orchestrator `run.dir` optional, require `proxy.tls.fqdn`, guard empty gateway routes
- BUGFIX [code]: pass log level to router template, validate CLI `-T/--timeout`, and shut down only once
- UPDATE [infr, code]: upgrade NPM and Docker container dependencies, adjusting typed Hapi routes
- CLEANUP [code]: remove config `any` casts and duplicate `mosquitto_passwd` calls in orchestrator

0.9.10 (2026-07-27)
-------------------

- FEATURE: acquire and renew Let's Encrypt certificates in the orchestrator via @certd/acme-client
- FEATURE: add optional proxy.tls.staging option to order against the Let's Encrypt staging directory

0.9.9 (2026-07-13)
------------------

- FEATURE: add backend "share" option and CLI -s for MQTT5 shared-subscription load-balancing
- IMPROVEMENT: use linux/arm64 for QUICK Docker builds on en4 host
- BUGFIX: skip proxy backend SSL verification in HAProxy router to avoid cert problems

0.9.8 (2026-06-22)
------------------

- FEATURE: add shared logger module with a `logSink` option to capture structured log records across all services

0.9.7 (2026-06-22)
------------------

- BUGFIX: increase HAProxy tunnel and tune MQTT keepalive/reconnect timeouts to circumvent connection problems

0.9.6 (2026-06-18)
------------------

- IMPROVEMENT: support QUICK single-platform Docker builds in stx config
- UPDATE: bump base versions and pin sub-images to "latest" in junction.dockerfile

0.9.5 (2026-06-10)
------------------

- IMPROVEMENT: accept a pre-connected MQTT client and move the broker URL into the options

0.9.4 (2026-06-10)
------------------

- BUGFIX: change the API re-export strategy

0.9.3 (2026-06-10)
------------------

- FEATURE: add nftables router type as alternative to HAProxy in orchestrator
- FEATURE: add backend "watch" option and CLI --no-watch to disable filesystem watching
- IMPROVEMENT: publish packages to the GitHub container registry
- CLEANUP: add back trailing blank lines in source files

0.9.2 (2026-06-08)
------------------

- FEATURE: add option -e/--env-file to load a particular .env file
- IMPROVEMENT: improve MQTT/broker/HAProxy logging and connection observability
- IMPROVEMENT: distinguish URL path (WebSocket connect) from MQTT topic (communication)
- IMPROVEMENT: give MQTT client an explicit client id (reused by MQTT+ too)
- IMPROVEMENT: improve startup ordering by avoiding retries
- BUGFIX: fix cache hits/misses for index files ("/" vs "index.html")
- BUGFIX: fix MQTT bridge transfer and replace broken broker ACLs with MQTT+ ones
- UPDATE: update NPM dependencies and add nanoid
- CLEANUP: remove debugging aid and keep debugging scripts in stx config

0.9.1 (2026-06-08)
------------------

- UPGRADE: upgrade NPM dependencies

0.9.0 (2026-06-08)
------------------

(first rough cut of library)

