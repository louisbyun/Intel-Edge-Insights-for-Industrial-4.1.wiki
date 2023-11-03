Error importing a file: ModuleNotFoundError: No module named

You should add all python files in Dockerfile then compile it.

COPY ./*.py /app/
COPY ./config.json /app/