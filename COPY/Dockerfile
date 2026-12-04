FROM almalinux
# RUN  dnf install nginx -y 
ENV duration="10HRS" 
WORKDIR /app
ADD http://raw.githubusercontent.com/daws-92s/dockerfiles/refs/heads/main/ENV/Dockerfile /tmp
COPY sample.txt/ /tmp
CMD ["sleep", "300"]

