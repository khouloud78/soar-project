# Scénario 1 : force brute SSH
- Tactique : Credential Access (TA0006)
- Technique : Brute Force (T1110)
- Test : 10 connexions SSH avec un utilisateur inexistant
- Détection attendue : règles Wazuh 5710 puis 5712
- Trace : docs/traces/scenario1_alerte.json
