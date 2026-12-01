# Prática: GHCR

Aplicação Flask simples com uma única rota (`/`) que exibe **Prática: GHCR**, empacotada em imagem Docker e publicada no GitHub Container Registry.

## Imagem

```
ghcr.io/kelvinfff/pratica-ghcr:1.0
ghcr.io/kelvinfff/pratica-ghcr:latest
```

## Executar

```bash
docker run -d -p 5000:5000 ghcr.io/kelvinfff/pratica-ghcr:latest
curl http://localhost:5000
```

## Build e publicação

```bash
docker build -t ghcr.io/kelvinfff/pratica-ghcr:1.0 .
docker tag ghcr.io/kelvinfff/pratica-ghcr:1.0 ghcr.io/kelvinfff/pratica-ghcr:latest
echo $GITHUB_TOKEN | docker login ghcr.io -u kelvinfff --password-stdin
docker push ghcr.io/kelvinfff/pratica-ghcr:1.0
docker push ghcr.io/kelvinfff/pratica-ghcr:latest
```

## Executar sem Docker

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Acesse http://localhost:5000
