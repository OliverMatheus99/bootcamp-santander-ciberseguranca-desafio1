# bootcamp-santander-ciberseguranca-desafio1
 Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux



# Laboratório de Auditoria de Credenciais com Kali Linux e Medusa

> Projeto educacional desenvolvido em ambiente virtual isolado para estudar tentativas de autenticação, força bruta, password spraying e medidas de defesa.

## 1. Objetivo

Este projeto tem como objetivo construir um laboratório controlado para compreender como tentativas repetidas de autenticação podem afetar serviços de rede e aplicações web. A atividade utiliza o Kali Linux, a ferramenta Medusa e sistemas intencionalmente vulneráveis, como o Metasploitable 2 e o DVWA.

Além de executar testes autorizados, o projeto registra a metodologia, os comandos utilizados, as evidências observadas e recomendações para reduzir o risco de comprometimento de contas.


## 2. Arquitetura do laboratório

O ambiente é composto por máquinas virtuais no Oracle VM VirtualBox, conectadas por uma rede **Host-only** ou outra rede interna isolada equivalente.

| Máquina / componente | Função | Endereço IP |
|---|---|---|
| Kali Linux | Estação de auditoria; execução do Medusa, Nmap e ferramentas auxiliares | `192.168.56.102` |
| Metasploitable 2 | Máquina de destino com serviços vulneráveis para fins educacionais | `192.168.56.101` |
| DVWA | Aplicação web vulnerável utilizada no cenário de autenticação HTTP | `192.168.56.101/dvwa/login.php |

### 2.1 Configuração de rede

1. Criar ou selecionar uma rede Host-only no VirtualBox.
2. Conectar as interfaces de rede das VMs do laboratório a essa rede.
3. Evitar o modo *Bridged Adapter*, pois ele pode expor a máquina vulnerável à rede física.
4. Confirmar que Kali e alvo estão na mesma faixa de endereços.
5. Criar snapshots das VMs antes de iniciar os testes, para permitir a restauração do ambiente.

Comandos de verificação no Kali:

ip -a 
ip route
ping -c 4 192.168.56.101

Preencher após configurar:

- **Rede Host-only:** 
- **Faixa de rede:** 192.168.56.0/24>
- **IP do Kali:** 192.168.56.102
- **IP do alvo:** 192.168.56.101

## 3. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional da estação de auditoria |
| Medusa | Auditoria controlada de autenticação em serviços compatíveis |
| Nmap | Identificação de hosts, portas e serviços disponíveis no laboratório |
| Metasploitable 2 | Sistema vulnerável para prática em ambiente educacional |
| DVWA | Aplicação web intencionalmente vulnerável para estudo de segurança |
| VirtualBox | Virtualização e isolamento do laboratório |
| Git e GitHub | Versionamento e publicação da documentação |

### 3.1 Informações de versão

Preencher com as versões efetivamente instaladas:

| Componente | Versão utilizada |
|---|---|
| Kali Linux | 6.18.12 |
| Medusa | v2.3 |
| Nmap | 7.98 |
| VirtualBox | 7.2.4 |
| Metasploitable 2 | 2.0.0 |

Comandos para coletar algumas versões no Kali:


hostnamectl
medusa -v
nmap -v


## 4. Preparação do Medusa

Instalação, caso a ferramenta ainda não esteja disponível:

```bash
sudo apt update
sudo apt install medusa
```

Verificar a instalação e os módulos disponíveis:

```bash
medusa -V
medusa -d
```

Consultar as opções de um módulo específico:

```bash
medusa -M ftp -q
medusa -M smbnt -q
mkdir -p logs
```

A disponibilidade e o nome dos módulos podem variar conforme a versão e a compilação instalada. Confirmar a lista apresentada por `medusa -d` antes de registrar os comandos finais.

## 5. Reconhecimento dos serviços do laboratório

Antes de qualquer tentativa de autenticação, identificar somente os serviços necessários no endereço privado da VM de destino.

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```


## 6. Wordlists de laboratório


Exemplo de conteúdo fictício para fins de documentação:

`users.txt`

``'
user
mfadmin
admin
root
```

`pass.txt`

``'
12345
passwd
qwerty
mfadmin
```


## 7. Cenário 1 — Auditoria de autenticação FTP

**Objetivo:** observar como um serviço FTP responde a tentativas de autenticação feitas com uma lista pequena de senhas de laboratório.

**Pré-requisitos:** serviço FTP ativo na VM de destino, conta de teste autorizada e conectividade entre as VMs.

Exemplo de comando — substituir os campos pelos dados privados do próprio laboratório:

```bash
medusa -h 192.168.56.101 - U users.txt -P pass.txt -M web-form \
  -m FORM:"/dvwa/login.php"
  -m FORM-DATA:"POST?username=&password=&Login=Login"
  -m DENY-SIGNAL:"Login failed"
  -t 24
```

Lembrando que os comandos utilizados nesse ambiente foram diferentes do curso pois tive que baixar diversos pacotes, e adaptar para receber o resultado SUCESS.

**Validação:** não considerar uma tentativa bem-sucedida apenas por uma mensagem isolada. Confirmar o resultado por meio de um acesso controlado ao serviço, usando a conta de laboratório, e registrar a evidência sem expor a senha.

**Resultado observado:** SUCESS


## 9. Cenário 3 — Enumeração e password spraying em SMB

**Objetivo:** compreender a exposição de informações de usuários em um serviço SMB e demonstrar, com uma única senha de teste previamente definida, como o password spraying difere da tentativa de muitas senhas contra uma única conta.

### 9.1 Enumeração de informações SMB

Verificar primeiro se as portas SMB estão disponíveis. Quando aplicável à versão do serviço e às permissões configuradas, uma consulta de enumeração pode ser realizada no alvo isolado:

```bash
nmap -p 139,445 --script smb-enum-users 192.168.56.101
```

Outra ferramenta de enumeração SMB pode ser utilizada, desde que esteja instalada e seja executada apenas contra a VM do laboratório. A enumeração pode ser bloqueada pelo serviço; ausência de resultados não prova que não existam usuários.

Registrar quais informações foram retornadas, quais foram negadas e se foi necessário autenticar. Não presumir que a enumeração foi bem-sucedida sem evidência.

### 9.2 Password spraying controlado

No password spraying, uma senha de teste é verificada contra uma lista limitada de contas autorizadas. Para manter o experimento seguro, utilizar somente contas criadas para o laboratório e uma senha artificial definida previamente.

Exemplo de estrutura do comando, após confirmar que o módulo `smbnt` está disponível:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt (para descobrir as vulnerabilidades)
```

- criar a lista de usuário

echo -e "user\nmfsadmin\nservice" > smb_users.txt

- criar a lsita de senhas

echo -e "password\n123456\nWelcome123\nmsfadmin" > senha_spray.txt

```bash
medusa -h 192.168.56.101 -U smb_users.txt - P senha_spray.txt -M smbnt -t 2 -T 50 \
  -O logs/smb-spraying.log
```

**Resultado do password spraying:** ACCOUNT FOUND - Access Allowed




### 10 Diferenças entre os métodos

- **Força bruta tradicional:** testa várias senhas contra uma conta ou um conjunto limitado de contas.
- **Password spraying:** testa uma senha comum ou previamente escolhida contra várias contas, buscando reduzir a quantidade de tentativas por usuário.
- **Enumeração de usuários:** busca identificar nomes ou informações de contas existentes; não significa, por si só, que houve autenticação ou comprometimento.

## 11. Recomendações de mitigação

Os testes demonstram por que serviços e aplicações devem implementar controles de autenticação em camadas. Recomendações:

1. **Senhas fortes e exclusivas:** exigir senhas longas, bloquear senhas conhecidas como comprometidas e evitar reutilização.
2. **MFA:** habilitar autenticação multifator sempre que possível, especialmente para acessos administrativos e remotos.
3. **Limitação de tentativas:** aplicar rate limiting, atrasos progressivos e bloqueios temporários cuidadosamente calibrados para reduzir força bruta sem facilitar negação de serviço.
4. **Monitoramento e alertas:** acompanhar falhas de autenticação, volume de tentativas, origem dos acessos e padrões distribuídos entre várias contas.
5. **Proteção contra enumeração:** evitar mensagens que revelem se um nome de usuário existe e restringir consultas anônimas desnecessárias.
6. **Proteção de aplicações web:** implementar proteção CSRF, gerenciamento seguro de sessão, CAPTCHA adaptativo quando adequado e controles no servidor — nunca depender apenas de validação no navegador.
7. **Segurança SMB:** restringir TCP 139/445 às redes e hosts necessários, desabilitar SMBv1 quando não for indispensável, aplicar atualizações e exigir autenticação apropriada.
8. **FTP seguro:** evitar FTP sem criptografia para credenciais; quando necessário, preferir SFTP ou FTPS e restringir a exposição do serviço.
9. **Privilégio mínimo:** manter contas de teste e contas operacionais com permissões estritamente necessárias.
10. **Resposta a incidentes:** registrar eventos, investigar padrões anormais e estabelecer um procedimento para desbloqueio e recuperação de contas.


## 12. Conclusão

O laboratório permite observar, de forma controlada, como serviços FTP, SMB e aplicações web tratam tentativas de autenticação. A atividade também reforça que a identificação de uma vulnerabilidade precisa ser acompanhada de validação, análise do impacto e recomendações de mitigação.


## 14. Referências

- [Kali Linux — Medusa](https://www.kali.org/tools/medusa/)
- [Medusa — documentação oficial](https://jmk-foofus.github.io/medusa/medusa.html)
- [Medusa — módulo FTP](https://jmk-foofus.github.io/medusa/medusa-ftp.html)
- [Medusa — módulo HTTP](https://jmk-foofus.github.io/medusa/medusa-http.html)
- [Medusa — módulo SMBNT](https://jmk-foofus.github.io/medusa/medusa-smbnt.html)
- [DVWA — repositório oficial e instruções](https://github.com/digininja/DVWA)
- [Nmap — documentação oficial](https://nmap.org/book/)
- [GitHub — sintaxe básica de Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
