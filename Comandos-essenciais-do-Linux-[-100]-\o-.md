
1.	Operações de arquivo:
•	ls: Lista todos os arquivos e diretórios no atual trabalho diretório
•	ls -R: também lista arquivos em subdiretórios
•	ls -a: mostra arquivos ocultos
•	ls -al: lista arquivos e diretórios com informações detalhadas como permissões, tamanho, proprietário, etc. • cd directoryname: Altera o diretório
•	cd ..: sobe um nível
•	pwd: Exibe o diretório de trabalho atual. • cat > filename: Cria um novo arquivo
•	cat filename: Exibe o conteúdo do arquivo • cat file1 file2 > file3: Une dois arquivos (file1 e file2) e armazena a saída em um novo arquivo (file3)
•	touch filename: cria ou modifica um arquivo
•	rm filename: Exclui um arquivo
•	cp origem destino: Copia arquivos do caminho de origem para o caminho de destino
•	destino de origem mv: move arquivos do caminho de origem para o caminho de destino
•	find / -name filename: Encontra um arquivo ou diretório pelo seu nome começando pela raiz
•	arquivo filename: Determina o tipo de arquivo • less filename: Visualiza o conteúdo do arquivo página por página
•	head filename: exibe as primeiras dez linhas de um arquivo
•	tail filename: exibe as últimas dez linhas de um arquivo
•	lsof: Mostra quais arquivos são abertos por qual processo. • du -h --max- profundidade=1: Mostra o tamanho de cada diretório. Usar
--max-profundidade=1 para limitar a saída ao diretório atual e seu filhos imediatos.
•	fdisk: comando de manipulação de partição de disco.
 
2.	Operações de diretório:
•	mkdir directoryname: Cria um novo diretório no presente diretório de trabalho
•	rmdir directoryname: exclui um diretório
•	cp -r source destination: copia diretórios recursivamente
•	mv olddir newdir: renomeia diretórios
•	find / -type d -name directoryname: Encontra um diretório começando em raiz

3.	Operações de Processo:
•	ps: exibe seus processos atualmente ativos
•	top: Exibe todos os processos em execução
•	kill pid: Encerra o processo com o pid fornecido • pkill name: Encerra o processo com o nome fornecido • bg: Retoma os trabalhos suspensos sem trazê-los para primeiro plano • fg: Traz o trabalho mais recente para o primeiro plano
•	fg n: Coloca a tarefa n em primeiro plano. • renice +n [pid]:
Altera a prioridade de um processo em execução. • &>filename: redireciona o stdout e o stderr para o arquivo nome do arquivo.
•	1>filename: Redireciona o stdout para o arquivo filename.
•	2>filename: Redireciona stderr para arquivo filename.

4.	Permissões de arquivo:
•	chmod octal filename: Altere as permissões do arquivo para octal, que pode estar entre 0 (sem permissões) a 7 (permissões completas)
•	chown nome_do_proprietário nome_do_arquivo: Alterar proprietário do arquivo • chgrp nome_do_grupo nome_do_arquivo: Alterar proprietário do grupo
 
5.	Rede:
•	ping host: executa ping em um host e gera resultados
•	domínio whois: obtenha informações whois para o domínio
•	dig domain: obtenha informações de DNS para o domínio
•	netstat -pnltu: exibe diversas informações relacionadas à rede, como como conexões de rede, tabelas de roteamento, estatísticas de interface, etc.
•	ifconfig: Exibe endereços IP de todas as interfaces de rede
•	ssh user@host: login remoto no host como usuário
•	scp: transfere arquivos entre hosts via ssh
•	wget url: Baixe arquivos da web
•	curl url: envia uma solicitação para um URL e retorna a resposta
•	domínio traceroute: Imprime a rota que um pacote percorre para chegar o domínio.
•	domínio mtr: mtr combina a funcionalidade do traceroute e ping programas em uma única ferramenta de diagnóstico de rede.
•	ss: Outro utilitário para investigar soquetes. É um estilo mais moderno alternativa ao netstat.
•	nmap: Ferramenta de exploração de rede e scanner de segurança.
•	comando | padrão grep: canaliza a saída do comando para grep para procurando
•	echo 'text': Imprime texto
•	nome do arquivo sed 's/string1/string2/g': substitui string1 por string2 no nome do arquivo
•	diff file1 file2: Compara dois arquivos e mostra as diferenças • wc filename: Conta linhas, palavras e caracteres em um arquivo
•	awk: Uma linguagem de programação versátil para trabalhar com arquivos.
•	sed -i 's/string1/string2/g' nome do arquivo: substitua string1 por string2 no nome do arquivo. A opção -i edita o arquivo no local.
•	cut -d':' -f1 /etc/passwd: Recorta o primeiro campo de cada linha /etc/passwd, usando dois pontos como delimitador de campo.

8.	Uso do disco:
•	df: mostra o uso do disco
•	du: mostra o uso do espaço do diretório
•	grátis: mostra o uso de memória e swap
•	whereis app: mostra possíveis localizações do aplicativo

9.	Informações do sistema:
•	data: mostra a data e hora atuais
•	cal: mostra o calendário deste mês
•	tempo de atividade: mostra o tempo de atividade atual
•	w: Exibir quem está online
•	whoami: Com quem você está conectado
•	uname -a: Mostra informações do kernel
•	df -h: uso do disco em formato legível por humanos
•	du -sh: uso do disco do diretório atual em formato legível por humanos
•	free -m: Mostra a memória livre e usada em MB

10.	Instalações de pacotes:
•	sudo apt-get update: atualiza listas de pacotes para atualizações
•	sudo apt-get upgrade: atualiza todos os pacotes atualizáveis
•	sudo apt-get install pkgname: Instale o pkgname
•	sudo apt-get remove pkgname: remove pkgname

11.	Outros (usados principalmente em scripts):
•	comando1; comando2: execute comando1 e depois comando2
•	command1 && command2: Execute o comando2 se o comando1 for bem-sucedido
•	comando1 || comando2: Execute o comando2 se o comando1 não for bem-sucedido
•	comando &: Executa o comando em segundo plano

12.	Controle de versão (comandos Git):
•	git init: inicializa um repositório git local
•	git clone url: Crie uma cópia local de um repositório remoto • git add filename: Adicione um arquivo à área de teste
•	git commit -m "Commit message": confirma alterações com uma mensagem
•	git status: verifica o status do diretório de trabalho
•	git pull: extrai as alterações mais recentes do repositório remoto
•	git push: envia alterações por push para o repositório remoto
•	git branch: lista todas as filiais locais
•	git branch branchname: Crie uma nova branch • git checkout branchname: Mude para uma branch
•	git merge branchname: Mescla uma ramificação na ramificação ativa
•	git stash: alterações no stash em um diretório de trabalho sujo
•	git stash apply: aplica alterações de um stash
•	git log: visualizar histórico de commits
•	git reset: redefine seu ponteiro HEAD para um commit anterior
•	git rm filename: remove um arquivo do controle de versão
•	git rebase: Reaplica commits em cima de outra dica base.
•	git revert: crie um novo commit que desfaz todas as alterações
feito em um commit específico e, em seguida, aplique-o ao branch atual.
•	git cherry-pick commitID: aplique as alterações introduzidas por alguns commits existentes.

13.	Variáveis de Ambiente:
•	env: exibe todas as variáveis de ambiente • echo
$VARIABLE: exibe o valor de uma variável de ambiente • export VARIABLE=value:
define o valor de uma variável de ambiente
•	alias new_command='old_command options': Crie um novo comando que executa o comando antigo com as opções especificadas.
•	echo $PATH: Imprime a variável de ambiente PATH.
•	export PATH=$PATH:/new/path: Adicione /new/path ao PATH.

14.	Agendamento de trabalhos (Cron Jobs):
•	crontab -l: lista todos os seus cron jobs
•	crontab -e: edite seus cron jobs
•	crontab -r: Remova todos os seus cron jobs
•	crontab -v: exibe a última vez que você editou seus cron jobs
•	arquivo crontab: instale um cron job a partir de um arquivo
•	Comando @reboot: programe um trabalho para ser executado na inicialização

15.	Instalações de pacotes (usando pip, um instalador de pacotes Python):
•	pip install packagename: Instale um pacote Python.
•	pip desinstalar nomedopacote: Desinstala um pacote Python. • pip freeze > requisitos.txt: Congela os pacotes instalados em
um arquivo de requisitos.
•	pip install -r requisitos.txt: instala pacotes de um arquivo de requisitos.
 
16.	ShellScript:
•	#!/bin/bash: Linha Shebang para especificar o interpretador de script. • $0, $1, ..., $9, ${10}, ${11}:
argumentos de script. • se [condição]; então ... fi: declaração if em scripts bash. •
para i em {1..10}; faça ... pronto: loop for em scripts bash. • enquanto [condição]; faça ... pronto: loop while em scripts bash. • nome da função() {...}: Defina uma função.

17.	Monitoramento e desempenho do sistema:
•	iostat: relata estatísticas da Unidade Central de Processamento (CPU) e estatísticas de entrada/ saída para dispositivos, partições e rede
sistemas de arquivos.
•	vmstat: relata informações sobre processos, memória, paginação, bloco IO, traps, discos e atividade de CPU.
•	htop: Um visualizador de processos interativo para sistemas Unix. É um mais alternativa amigável ao topo.

10.	Pesquise e encontre:
•	localizar nome do arquivo: Encontre um arquivo pelo seu nome. O banco de dados atualizado por comando atualizado.
•	whereis programname: Localize o binário, a fonte e a página do manual arquivos para um comando.
•	which commandname: Mostra o caminho completo dos comandos (shell).

11.	Compactação/Arquivos:
•	tar -cvf archive.tar dirname/: Cria um arquivo tar.
•	tar -xvf archive.tar: extrai um arquivo tar.
•	tar -jcvf archive.tar.bz2 dirname/: cria um bz2 compactado arquivo.
•	tar -jxvf archive.tar.bz2: Extraia um arquivo bz2.

12.	Uso do disco:
•	dd if=/dev/zero of=/tmp/output.img bs=8k count=256k: crie um arquivo de um determinado tamanho para testar a velocidade do disco.
•	hdparm -Tt /dev/sda: mede a velocidade de leitura do seu disco rígido.

13.	Outros:
•	yes > /dev/null &: Use este comando para levar um sistema ao seu limite. • :(){ :|:& };:: Uma bomba bifurcada – manuseie com cuidado. Não execute esse comando em um sistema de produção.
Lembre-se, você sempre pode usar o comando man (por exemplo , man ls) para obter mais informações sobre cada comando.