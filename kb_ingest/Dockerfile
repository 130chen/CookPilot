FROM python:3.11-slim AS base

ENV PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    POETRY_VIRTUALENVS_CREATE=false \
    PATH="/app/.venv/bin:$PATH"

WORKDIR /app

# 安装系统依赖
RUN set -eux; \
    . /etc/os-release; \
    printf '%s\n' \
        "deb https://mirrors.aliyun.com/debian ${VERSION_CODENAME} main contrib non-free non-free-firmware" \
        "deb https://mirrors.aliyun.com/debian ${VERSION_CODENAME}-updates main contrib non-free non-free-firmware" \
        "deb https://mirrors.aliyun.com/debian-security ${VERSION_CODENAME}-security main contrib non-free non-free-firmware" \
        > /etc/apt/sources.list; \
    rm -f /etc/apt/sources.list.d/*
# System dependencies for psycopg2
RUN apt-get update -o Acquire::Retries=5 \
    && apt-get install -y --no-install-recommends -o Acquire::Retries=5 --fix-missing build-essential libpq-dev git \
    && rm -rf /var/lib/apt/lists/*

# 依赖清单，先做依赖安装
COPY requirements.txt .
RUN python -m pip install --upgrade pip -i https://mirrors.ustc.edu.cn/pypi/simple \
 && pip install -r requirements.txt -i https://mirrors.ustc.edu.cn/pypi/simple

# `.env` is supplied at runtime via docker-compose `env_file` / environment variables.
# Do not bake secrets into the image, and avoid build failures when the file is absent.

# 源码
COPY kb_service ./kb_service
COPY main.py ./
COPY entrypoint.sh ./entrypoint.sh
RUN chmod +x /app/entrypoint.sh && \
    sed -i 's/\r$//' /app/entrypoint.sh

EXPOSE 8000

ENTRYPOINT ["./entrypoint.sh"]
CMD ["uvicorn", "kb_service.main:app", "--host", "0.0.0.0", "--port", "8000"]
