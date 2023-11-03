Error importing a file: ModuleNotFoundError: No module named

You should add all python files in Dockerfile then compile it.

COPY ./*.py /app/
COPY ./config.json /app/


For example, if use the pybub, you should add in the requirements.txt also
and add in the Dockerfile.

`RUN pip3 install pydub`