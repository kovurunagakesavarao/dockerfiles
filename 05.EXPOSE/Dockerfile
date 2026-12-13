FROM amallinux:9
EXPOSE "before install"
RUN dnf install nginx -y
EXPOSE "install installed"
CMD ["nginx", "-g", "daemon off;"]
EXPOSE "enabled nginx"
