# Utilise l'image officielle n8n
FROM n8nio/n8n:latest

# Expose le port 5678
EXPOSE 5678

# Commande pour démarrer n8n avec tunnel Render
CMD ["n8n", "start", "--tunnel"]

