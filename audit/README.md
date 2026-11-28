# Audit de sécurité DevSecOps — PurpleKEY

Pipeline : [`.github/workflows/security.yml`](../.github/workflows/security.yml) (GitHub Actions, à chaque push, PR, et chaque lundi).

| Type | Outil | Cible |
|---|---|---|
| SAST | Bandit | code Python (`core`, `storage`, `services`, `ui`, `config.py`, `main.py`) |
| SAST | Semgrep (`p/python`, `p/secrets`) | tout le dépôt |
| SCA | pip-audit | `requirements.txt` |

Les résultats SARIF sont aussi envoyés dans l'onglet *Security → Code scanning*.

## Avant / après

| Outil | Avant (`audit/before/`) | Après (`audit/after/`) |
|---|---|---|
| Bandit | 1 finding Medium (B306, CWE-377) | 0 |
| Semgrep | 0 | 0 |
| pip-audit | 10 advisories distincts (`cryptography` 42.0.8 : 7, `cbor2` 5.6.4 : 3) | 0 |

> Le rapport texte de pip-audit est vide quand aucune vulnérabilité n'est trouvée ; la preuve « après » est `after/pip-audit.json` (`"vulns": []` pour chaque dépendance).

## Findings et remédiation

### 1. Bandit B306 — `tempfile.mktemp` (CWE-377), `ui/login_window.py`
- **Analyse** : `mktemp` renvoie un nom sans créer le fichier, ce qui ouvre une fenêtre de course (TOCTOU). Le code concerné est le bloc de test manuel `if __name__ == "__main__"`, donc impact réel faible, mais inacceptable dans un gestionnaire de mots de passe.
- **Correction** : `tempfile.TemporaryDirectory()` + chemin du coffre à l'intérieur (le dossier est supprimé automatiquement). L'import `tempfile`, absent du fichier, a aussi été ajouté.

### 2. `cbor2` 5.6.4 → 5.9.0 (3 advisories)
- CVE-2025-68131 (état partagé conservé entre décodages), CVE-2025-64076 (lecture hors limites / fuite mémoire dans l'extension C), CVE-2026-26209 (récursion non bornée → déni de service).
- **Analyse** : `FileStorage` appelle `cbor2.load()` sur le fichier du coffre **avant** le déchiffrement. Un attaquant ayant un accès en écriture au fichier peut le remplacer par un CBOR piégé et faire planter l'application. Risque local, sévérité faible à moyenne.
- **Correction** : mise à jour vers 5.9.0, qui corrige les trois.

### 3. `cryptography` 42.0.8 → 50.0.2 (7 advisories)
- Concernent la validation X.509, les courbes elliptiques SECT et l'OpenSSL embarqué dans la wheel (TLS).
- **Analyse d'atteignabilité** : PurpleKEY n'utilise que `AESGCM`. Aucun de ces chemins de code n'est appelé, donc **non exploitable en l'état**.
- **Correction** : mise à jour par hygiène. 49.0.0 n'a pas été retenue car elle est elle-même concernée par un advisory corrigé en 50.0.0 ; la 50.0.2 est la dernière version au moment de l'audit.

## Vérifications après correction
- pip-audit : aucune vulnérabilité connue.
- Bandit et Semgrep : 0 finding.
- Tests unitaires (`test_crypto`, `test_auth`) et scénario complet du coffre (création, verrouillage, déverrouillage, mauvais mot de passe → `InvalidTag`, rechargement depuis le fichier) validés avec les nouvelles versions.

## Limites
- Les scans ne bloquent pas la CI (`continue-on-error`) : un job vert ne signifie pas « 0 finding », il faut lire les rapports.
- Les SAST ne couvrent pas les tests (`tests/`) ; ils utilisent encore `mktemp`.
- OWASP ZAP (DAST) n'est pas applicable à PurpleKEY (application de bureau, sans surface HTTP) ; il est exécuté contre DVWA dans un workflow séparé.
