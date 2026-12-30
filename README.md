# CHICA Infra (Baseline 2026-12-30)

Mapeamento de origem no servidor `chica.dev.hospitalarsaude.app.br`:
- `systemd/` -> `/etc/systemd/system/chica-*.service`
- `apache/` -> `/etc/apache2/sites-enabled/chica-*.conf`
- `env-examples/` -> templates sanitizados de `/etc/chica/*.env`, backend, litellm e autonoma-v2
- `python-venvs/` -> `pip freeze` dos ambientes em `/opt/chica/venvs/{litellm,ocr,sidecars,voz}`

Segredos intencionalmente fora do Git:
- Arquivos `.env` reais
- Credencial Firebase em `/var/www/chica/firebase/`
