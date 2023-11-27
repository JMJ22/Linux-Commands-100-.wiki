1 - copiar a chave pública para dentro do arquivo /home/usuário/.ssh/authorized_keys
vi /home/usuário/.ssh/authorized_keys

2 - dar permissões (caso seja para acesso sem senhas):
chmod 600 /home/usuário/.ssh/authorized_keys
chmod 700 /home/usuário/.ssh/
chmod 750 /home/usuário/
