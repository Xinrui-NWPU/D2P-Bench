FROM d2p-bench/json-base:latest

ENV HTTP_PROXY=http://172.17.0.1:10811
ENV HTTPS_PROXY=http://172.17.0.1:10811
ENV NO_PROXY=localhost,127.0.0.1,::1
ENV no_proxy=localhost,127.0.0.1,::1

COPY fix.patch /home/
COPY test.patch /home/
COPY check_git_changes.sh /home/
COPY prepare.sh /home/
COPY run.sh /home/
COPY test-run.sh /home/
COPY fix-run.sh /home/


RUN bash /home/prepare.sh

ENV HTTP_PROXY=""
ENV HTTPS_PROXY=""
ENV NO_PROXY=""
ENV no_proxy=""

