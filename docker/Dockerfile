# ==========================================
# Stage 1: Builder (Compilação e Virtualenv)
# ==========================================
FROM python:3.15-slim-trixie AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DEBIAN_FRONTEND=noninteractive \
    VIRTUAL_ENV=/opt/venv

# Dependências apenas para compilar pacotes Python (C extensions, psycopg, pygraphviz, ldap, etc.)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      gcc build-essential python3-dev pkg-config \
      libgraphviz-dev libmagic-dev libpq-dev \
      libsasl2-dev libldap2-dev libssl-dev git && \
    rm -rf /var/lib/apt/lists/*

# Cria o virtualenv e o coloca no PATH
RUN python -m venv ${VIRTUAL_ENV}
ENV PATH="${VIRTUAL_ENV}/bin:${PATH}"

WORKDIR /build
COPY requirements/requirements.txt ./requirements/

# Instala dependências dentro do virtualenv
RUN pip install --no-cache-dir --upgrade pip setuptools && \
    pip install --no-cache-dir -r requirements/requirements.txt


# ==========================================
# Stage 2: Runtime (Imagem final enxuta)
# ==========================================
FROM python:3.15-slim-trixie AS runtime

# Setup env
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DEBIAN_FRONTEND=noninteractive \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:${PATH}"

# App env
ENV INTERLEGIS=/srv/interlegis \
    HOME=/srv/interlegis/sigi \
    SOCKS=/srv/interlegis/socks

# Settings env
ENV DEBUG=False \
    ADMINS="(('SIGI Administrator', 'sigi@interlegis.leg.br'),)" \
    EMAIL_PORT=25 \
    EMAIL_HOST=mail.interlegis.leg.br \
    EMAIL_HOST_USER='' \
    EMAIL_SUBJECT_PREFIX='[SIGI]' \
    EMAIL_USE_LOCALTIME=True \
    EMAIL_USE_TLS=False \
    EMAIL_USE_SSL=False \
    EMAIL_TIMEOUT=120 \
    DEFAULT_FROM_EMAIL=sigi@interlegis.leg.br \
    DATABASE_URL='sqlite:////:memory:'

# Instala apenas as bibliotecas de execução (runtime), sem compiladores (gcc, build-essential, *-dev)
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
      locales graphviz libmagic1 libpq5 postgresql-client \
      libsasl2-2 libldap-common libssl3 \
      vim nginx cron && \
    rm -rf /var/lib/apt/lists/*

# Set encode language/charset
ENV DESIRED_LANG=pt_BR.UTF-8
RUN sed -i -e "s/# ${DESIRED_LANG}.*/${DESIRED_LANG} UTF-8/" /etc/locale.gen && \
    locale-gen pt_BR.UTF-8 && \
    dpkg-reconfigure --frontend=noninteractive locales && \
    update-locale LANG=${DESIRED_LANG}
ENV LANG=${DESIRED_LANG}

# Copia o virtualenv pronto do stage builder
COPY --from=builder ${VIRTUAL_ENV} ${VIRTUAL_ENV}

# Create work and unix socket dirs
RUN mkdir -p ${HOME}/media ${HOME}/static ${SOCKS} /var/log/sigi

# Add sigi to container
WORKDIR ${HOME}
COPY . ${HOME}

# Prepare run scripts
RUN chmod +x ${HOME}/bin/run_sigi

# Static files
RUN python manage.py collectstatic --noinput --clear

# nginx setup
RUN rm -f /etc/nginx/sites-enabled/* && \
    ln -s ${HOME}/etc/nginx/sites-available/sigi.vhost /etc/nginx/sites-enabled/sigi.vhost

# schedule cron jobs (apontando para o python do virtualenv)
RUN (crontab -l 2>/dev/null || true; \
     echo "* * * * * ${VIRTUAL_ENV}/bin/python ${HOME}/manage.py runjob job_controller >> /var/log/sigi/cron.log 2>&1") | crontab -

EXPOSE 80/tcp 443/tcp
ENV DEBIAN_FRONTEND=teletype

VOLUME ["/srv/interlegis/sigi/media"]

# Start app
CMD ["/srv/interlegis/sigi/bin/run_sigi"]