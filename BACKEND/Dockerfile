# ---- Etapa 1: compila los programas Fortran ----
FROM python:3.12-slim AS fortran
RUN apt-get update \
    && apt-get install -y --no-install-recommends gfortran \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /src
COPY orbit-k1.f orbit-k2.f ./
RUN gfortran -O2 -o orbit-k1 orbit-k1.f \
    && gfortran -O2 -o orbit-k2 orbit-k2.f

# ---- Etapa 2: imagen final (sin compilador) ----
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_ENV=production \
    PORT=5000

# apt-get upgrade aplica los parches de seguridad de Debian aunque la imagen base esté desactualizada
# libgfortran5: runtime de los binarios Fortran · curl: healthcheck de Coolify
RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends libgfortran5 curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt gunicorn

COPY . .
COPY --from=fortran /src/orbit-k1 /src/orbit-k2 ./

RUN useradd --system --no-create-home appuser \
    && chmod 755 orbit-k1 orbit-k2
USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -fsS http://localhost:${PORT}/ || exit 1

CMD ["sh", "-c", "gunicorn app:app --bind 0.0.0.0:${PORT} --workers 2 --timeout 180"]
