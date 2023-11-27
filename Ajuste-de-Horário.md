Antes de executar tem que verificar se o servidor está com horário "no futuro", pode impactar a aplicação, por isso é recomendado parar a aplicação antes.

Para arrumar apenas os minutos na SunOS
date `date "+%m%d%H"`53`date "+%y"`

Verifique o SO com:
cat /etc/redhat-release

Para Red Hat 5.5 (Tikanga)
date +%T -s hh:mm:ss

Se a máquina for RHEL 6 ou menor
ntpstat
ntpdate -u ntp.redecorp.br

ou
ntpdate -u ntpndcq1.redecorp.br
ntpdate -u ntpndcq2.redecorp.br

RHEL 7 ou Maior
timedatectl