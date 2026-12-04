FROM almalinux:9
RUN dnf install nginx -y
# this will create Rohith user
RUN useradd Rohith
USER Rohith
CMD ["sleep", "2000"]