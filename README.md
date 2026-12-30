# Mini-projet SOAR

Wazuh 4.14.7 (Docker, single-node) sur AWS.

## Configuration
- Détection de vulnérabilités désactivée dans wazuh_manager.conf (hors périmètre, saturait le disque).
- Disque du serveur Wazuh : 70 Go.
