FROM odoo:17 as build

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

USER root

RUN apt-get update && apt-get install -y git

COPY requirements.txt /requirements.txt
RUN pip install --no-deps -r /requirements.txt

COPY ./entrypoint.sh /
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py

RUN ["chown", "odoo", "/entrypoint.sh"]
RUN ["chown", "odoo", "/usr/local/bin/wait-for-psql.py"]
RUN ["chmod", "+x", "/entrypoint.sh"]
RUN ["chmod", "+x", "/usr/local/bin/wait-for-psql.py"]

USER odoo

ENTRYPOINT ["/entrypoint.sh"]
CMD ["env", "ODOO_RC=/etc/odoo/odoo.conf", "python3", "-m", "odoo.addons.queue_job.jobrunner"]
