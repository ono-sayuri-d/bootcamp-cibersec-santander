# bootcamp-cibersec-santander
Projetos desenvolvidos durante o Bootcamp de Cibersegurança do Santander
---------------------------------------

# **Descrição do Primeiro Desafio**

Implementar, documentar e compartilhar um projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (por exemplo, Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

Configurar o ambiente: duas VMs (Kali Linux e Metasploitable 2) no VirtualBox, com rede interna (host-only).

Executar ataques simulados: força bruta em FTP, automação de tentativas em formulário web (DVWA) e password spraying em SMB com enumeração de usuários.

Documentar os testes: wordlists simples, comandos utilizados, validação de acessos e recomendações de mitigação.

⚠️ Atenção: Este desafio é flexível! Você pode seguir os cenários propostos (FTP, DVWA, SMB) ou adaptar à sua realidade: experimentar outras ferramentas, criar novas wordlists, explorar módulos/serviços diferentes, ou apenas documentar em detalhes o que aprendeu, com estudos, reflexões e exemplos de código. O mais importante é demonstrar seu entendimento e compartilhar sua jornada de aprendizado!
---------------------------------------

# **Resolução do Primeiro Desafio**

Para a realização do primeiro desafio, utilizou-se os conceitos de enumeração e nmap, além da ferramenta Medusa, disponível no Kali Linux para executar os ataques simulados.
- Nmap: resulta em uma tabela de portar que exibe o número da porta, nome do serviço e o estado, que pode ser aberto, filtrado, não filtrado ou fechado. As portas que apresentam um estado aberto, são vulneráveis e suscetíveis a ataques.
- Enumeração: processo que estabelece uma conexão ativa com hosts de destino para descobrir possíveis vetores de ataque, podendo ser usado para exploração do sistema.

Após a configuração do ambiente do Kali Linux e do Metasploitable 2 no VirtualBox, utilizando rede interna host-only, verificou-se o endereço de IP:

`$ ip a`

Tendo como retorno o endereço de IP: 192.168.56.103
<img width="809" height="332" alt="image" src="https://github.com/user-attachments/assets/696cfacd-2030-44ec-b29e-e52ad9949988" />


Com o endereço de IP da máquina que se deseja realizar o ataque, é necessário verificar se a conexão com a máquina está estabelecida:

`$ ping -c 3 192.168.56.103`

<ins>Obs:</ins> o número 3 antes do número de IP é para verificar a conexão com os 3 estados disponíveis
<img width="508" height="191" alt="image" src="https://github.com/user-attachments/assets/4d9fee9b-ca92-4328-8423-3f86a7b39db0" />


Após verificar a conexão com a máquina, aplicou-se a técnica de enumeração para verificar as portas que estão com o estado aberto, ou seja, que estão vulneráveis:

`$ nmap -sV -p 21,22,80,445,139 192.168.56.103`

- 21: FTP
- 22: SSH
- 80: HTTP
- 445: Microsoft-DS
- 139: NetBIOS

<img width="770" height="285" alt="image" src="https://github.com/user-attachments/assets/237296f9-8ae9-4c55-8f78-cc4bd23b6b3f" />

A partir do resultado obtido, podemos analisar que todas as portas estão fechadas.

## Ataque em cadeia, enumeração smb + password spraying

Conceitos importantes:
- smb: protocolo de comunicação da Microsoft utilizado em compartilhamento de arquivos, autenticação de usuários, comunicação entre Windows e Linux
- password spraying: ténica utilizada para se testar uma única senha para diversos usuários, dificultando a detecção de invasão pelo sistema

Como verificado anteriormente, as portas estão fechadas, ou seja, não estão vulneráveis. Para realizar o ataque no smb, primeiro vamos habilitar a porta:

`sudo systemctl enable --now smdb`

Para verificar se está ativo:

`systemctl status smbd`

Verificando novamente as portas vulneráveis na máquina:

`$ nmap -sV -p 21,22,80,445,139 192.168.56.103`

<img width="776" height="273" alt="image" src="https://github.com/user-attachments/assets/40bdcb7a-6732-4e29-9018-164c218d1081" />

Assim, as portas 139 e 445 estão vulneráveis para realização de ataques.

**Etapas**
1- Verificar as portas que estão abertas e gravar a resposta no arquivo enum4_output.txt

`$ enum4linux -a 192.168.103 | tee enum4_output.txt`

2- Abrir o arquivo gravado

`$ less enum4_output.txt`

3- Criar uma lista lista de usuários

`$ echo -e "user\nmsfadmin\nservice" > smb_users.txt` 

4- Password spraying

`$ echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt`

5- Ataque utilizando medusa

`$ medusa -h 192.168.56.103 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50`

<img width="1262" height="414" alt="image" src="https://github.com/user-attachments/assets/2c463143-e5ed-41c7-82b2-8c4c5b95ceb6" />

A partir da análise dos resultados, é possível observar que todas as tentativas falharam, significando que o alvo responde ao SMBD, porém requer autenticação ou não aceita sessão anônima ou nenhuma das senhas da lista funcionaram. 





