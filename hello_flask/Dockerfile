FROM python:3.8-slim
WORKDIR /fun
COPY app.py /fun/ 
RUN pip install flask
EXPOSE 5000
CMD ["python" , "app.py"]