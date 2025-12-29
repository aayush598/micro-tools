FROM redis:8-alpine

# Render requires binding to 0.0.0.0
CMD ["redis-server", "--bind", "0.0.0.0", "--protected-mode", "no", "--requirepass", "${REDIS_PASSWORD}"]
