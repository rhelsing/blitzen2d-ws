# Blitzen2D WebSocket Server

AnyCable-Go WebSocket server for Blitzen2D.

Deployed via Disco as a separate project, connects to the main blitzen-api for RPC.

## Environment Variables (set in Disco)

```
ANYCABLE_RPC_HOST=blitzen-api_anycable_rpc:50051
ANYCABLE_REDIS_URL=redis://blitzen-api_redis:6379/1
```
