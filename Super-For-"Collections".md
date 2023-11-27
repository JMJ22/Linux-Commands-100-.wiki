Para esses casos, é necessário um arquivo ips.txt contendo os ips que serão acessados.

for i in `cat ips.txt`; do echo -e "\n=======================\n\n $i \n "; ssh -q -o ConnectTimeout=2 root@$i "inserir o comando"; done

for i in `cat ips.txt`; do echo -e "\n=======================\n\n $i \n "; ssh -q -o ConnectTimeout=2 root@$i <nome do script; done

"grepando" as consoles
for i in `cat ips.txt`; do echo -e "\n=======================\n\n $i \n "; grep -i $i /etc/hosts /etc/consoles; done

