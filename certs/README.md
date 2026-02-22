## Certificati locali per `.test` con `mkcert`

Usa `mkcert` per generare certificati TLS locali affidabili per domini come `whoami.test`.

- Repository ufficiale: https://github.com/FiloSottile/mkcert
- Download/release (tutte le piattaforme): https://github.com/FiloSottile/mkcert/releases/latest
- Opzioni installazione/download macOS: https://github.com/FiloSottile/mkcert#installation
- Opzioni installazione/download Linux: https://github.com/FiloSottile/mkcert#linux
- Opzioni installazione/download Windows: https://github.com/FiloSottile/mkcert#windows

### 1) Installa `mkcert`

Installa usando uno dei link sopra, poi verifica:

```bash
mkcert --version
```

### 2) Installa la CA locale nel trust store

```bash
mkcert -install
```

### 3) Genera i file certificato per ogni dominio usato da Traefik

Esegui questi comandi da questa cartella (`certs`):

```bash
mkcert -cert-file whoami.test.pem -key-file whoami.test-key.pem whoami.test
mkcert -cert-file api.test.pem -key-file api.test-key.pem api.test
```

Questo crea:

- `whoami.test.pem`
- `whoami.test-key.pem`
- `api.test.pem`
- `api.test-key.pem`

Aggiungi un comando `mkcert` per ogni hostname che vuoi usare.

### 4) Registra i certificati generati nella configurazione dinamica di Traefik

In `traefik/dynamic.yml`, aggiungi ogni coppia certificato/chiave sotto `tls.certificates`:

```yaml
tls:
  stores:
    default:
      defaultCertificate:
        certFile: /etc/traefik/certs/whoami.test.pem
        keyFile: /etc/traefik/certs/whoami.test-key.pem

  certificates:
    - certFile: /etc/traefik/certs/api.test.pem
      keyFile: /etc/traefik/certs/api.test-key.pem
      # aggiungere qui altri certificati
```

### 5) Riavvia Traefik

Dalla root del progetto:

```bash
docker compose up -d --force-recreate
```
