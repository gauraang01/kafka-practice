FROM apache/airflow:2.6.0-python3.9

# Switch to root to copy & chmod
USER root

COPY ./script/entrypoint.sh /opt/airflow/script/entrypoint.sh
RUN chmod +x /opt/airflow/script/entrypoint.sh

# Switch back to airflow
USER airflow
