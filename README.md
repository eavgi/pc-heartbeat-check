# PC heartbeat check

Every 5 minutes GitHub Actions calls a private status URL (stored as the repo secret `STATUS_URL`).
If it does not answer 200 in three tries over about two minutes, the run fails and GitHub alerts the owner:
"Jarvis PC heartbeat lost". The repo holds no secrets and no data.
A monthly keepalive run keeps the schedule from being paused for inactivity.
