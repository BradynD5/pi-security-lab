# 00 - WireGuard VPN

Start here. Lets me manage the lab from college without exposing any other service.

## Steps
- [ ] Set up DuckDNS for a stable hostname
- [ ] Forward UDP 51820 on the home router to the Pi
- [ ] `cp .env.example .env`, fill in, `docker compose up -d`
- [ ] Peer configs/QR codes appear in `./config/peer_*` (show QR: `docker exec -it wireguard /app/show-peer laptop`)
- [ ] Import on laptop and phone, test from off the home network
- [ ] Check that the campus network allows outbound UDP 51820

## Notes
