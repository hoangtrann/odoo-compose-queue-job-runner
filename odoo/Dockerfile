FROM odoo:17

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

USER root

RUN apt-get update && apt-get install -y git

COPY requirements.txt /requirements.txt
RUN pip install --no-deps -r /requirements.txt

USER odoo
