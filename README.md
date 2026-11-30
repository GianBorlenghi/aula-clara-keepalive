# Aula Clara · Keepalive

Repositorio público mínimo para mantener despierto el servicio gratuito de Aula Clara en Render.

- Hace un `GET` a `https://aula-clara.onrender.com/api/health` cada 5 minutos.
- Render Free duerme los servicios tras 15 minutos sin tráfico; este ping evita que eso ocurra.
- El workflow `heartbeat.yml` hace un commit diario para que GitHub no desactive los workflows programados por inactividad.

No contiene código de la aplicación ni credenciales.
