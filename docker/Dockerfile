# =============================================================================
# Dockerfile — Ambiente de Data Analytics com JupyterLab
# Base: python:3.11-slim (imagem mínima, sem extras desnecessários do OS)
# =============================================================================

FROM python:3.11-slim

# ---------------------------------------------------------------------------
# 1. Metadados (OCI spec)
# ---------------------------------------------------------------------------
LABEL maintainer="datalab" \
      description="Ambiente JupyterLab para análise de dados" \
      org.opencontainers.image.version="3.11"

# ---------------------------------------------------------------------------
# 2. Variáveis de ambiente de build
#    JUPYTER_TOKEN e JUPYTER_PORT não têm padrão aqui — devem ser
#    fornecidos em runtime via .env (docker-compose env_file)
# ---------------------------------------------------------------------------
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    TZ=America/Sao_Paulo

# ---------------------------------------------------------------------------
# 3. Dependências de sistema (em uma única camada para minimizar layers)
#    tzdata: suporte a timezone
#    curl: usado pelo healthcheck
# ---------------------------------------------------------------------------
RUN apt-get update && apt-get install -y --no-install-recommends \
        tzdata \
        curl \
    && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime \
    && echo $TZ > /etc/timezone \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# ---------------------------------------------------------------------------
# 4. Usuário não-root
#    Criamos o grupo e usuário "jupyter" (uid/gid 1000)
#    Rodar como root em container é má prática de segurança
# ---------------------------------------------------------------------------
RUN groupadd --gid 1000 jupyter \
    && useradd --uid 1000 --gid jupyter --shell /bin/bash --create-home jupyter

# ---------------------------------------------------------------------------
# 5. Diretório de trabalho
# ---------------------------------------------------------------------------
WORKDIR /home/jupyter/workspace

# ---------------------------------------------------------------------------
# 6. Instalação de dependências Python
#    Copiamos apenas o requirements.txt primeiro — camada separada que só
#    é reconstruída quando as dependências mudam (cache eficiente)
#    --no-cache-dir: não armazena cache do pip na imagem final
# ---------------------------------------------------------------------------
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# ---------------------------------------------------------------------------
# 7. Ajuste de permissões
#    Garante que o usuário jupyter possua os diretórios de trabalho
# ---------------------------------------------------------------------------
RUN mkdir -p /home/jupyter/workspace/notebooks \
             /home/jupyter/workspace/data \
             /home/jupyter/.jupyter \
    && chown -R jupyter:jupyter /home/jupyter/workspace \
                                /home/jupyter/.jupyter

# ---------------------------------------------------------------------------
# 8. Troca para usuário não-root
# ---------------------------------------------------------------------------
USER jupyter

# ---------------------------------------------------------------------------
# 9. Porta exposta (fixa — configurada via JUPYTER_PORT em runtime)
# ---------------------------------------------------------------------------
EXPOSE 8888

# ---------------------------------------------------------------------------
# 10. Healthcheck
#     Verifica se o servidor Jupyter responde ao token configurado
# ---------------------------------------------------------------------------
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD curl -f http://localhost:${JUPYTER_PORT}/api \
        -H "Authorization: token ${JUPYTER_TOKEN}" || exit 1

# ---------------------------------------------------------------------------
# 11. Comando de inicialização
#     --no-browser: container não tem display
#     --ip=0.0.0.0: aceita conexões externas ao container
#     --ServerApp.token: namespace correto no JupyterLab 4.x
# ---------------------------------------------------------------------------
CMD ["sh", "-c", \
     "jupyter lab \
      --no-browser \
      --ip=0.0.0.0 \
      --port=${JUPYTER_PORT} \
      --ServerApp.token=${JUPYTER_TOKEN} \
      --notebook-dir=/home/jupyter/workspace/notebooks"]
