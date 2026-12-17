# Laboratório de auditoria de senhas com Medusa

Projeto educacional para praticar auditoria de autenticação em VMs próprias. O escopo deste guia é uma rede **host-only** do VirtualBox, sem rota para a internet e sem máquinas de terceiros.

## Objetivo

Demonstrar, com listas minúsculas e contas fictícias, como tentativas repetidas podem encontrar senhas fracas em FTP e SMB. Registrar evidências e propor controles defensivos.

## Limites do laboratório

- Use somente Kali Linux e Metasploitable 2 que você instalou localmente.
- Configure as duas VMs em rede **Host-only**. Não use modo Bridge, NAT com encaminhamento de portas ou IP público.
- A máquina vulnerável deve usar o IP privado `192.168.56.101` dentro da rede host-only `192.168.56.0/24`.
- Interrompa se o endereço, interface ou serviço não corresponder ao seu laboratório.
- Não use senhas reais, listas baixadas ou alvos externos.

## Arquivos

- `wordlists/users.txt` e `wordlists/passwords.txt`: dados fictícios mínimos para demonstração.
- `evidence/report-template.md`: roteiro de registro; campos de resultado ficam em branco até o laboratório ser executado.

## Preparação

1. Instale Kali Linux e Metasploitable 2 no VirtualBox.
2. Configure ambas as placas de rede como Host-only na mesma rede privada.
3. No Kali, confirme o endereço da VM alvo com `ip addr` no Metasploitable e confirme a rota local.
4. No Kali, confira se o módulo está disponível com `medusa -d`.
5. Atualize a VM de laboratório apenas quando isso for seguro para a imagem usada. Não exponha serviços vulneráveis à internet.

## Exemplo controlado: FTP

O comando abaixo tenta somente os pares fictícios da lista contra a VM fixa `192.168.56.101`, na porta 21. Revise o IP antes de executar:

```bash
medusa -h 192.168.56.101 -n 21 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 1 -f
```

`-t 1` limita a uma tentativa concorrente; `-f` encerra ao encontrar uma combinação válida. O comando não deve ser adaptado para endereços públicos ou contas reais.

## SMB e formulário web

Para SMB, verifique primeiro se a versão instalada do Medusa lista o módulo `smbnt` (`medusa -d`). Use uma única conta fictícia e a mesma VM host-only; não faça enumeração ampla. Registre no relatório o módulo e a versão utilizados. Se o módulo não existir, descreva a limitação em vez de trocar para um alvo externo.

Para DVWA, use somente uma instância local em VM host-only, com a segurança do DVWA ajustada para o exercício. Faça poucas tentativas manuais com usuários fictícios, observe o bloqueio/registro e restaure a configuração ao final. Este pacote não automatiza tentativas contra formulários.

## O que observar

- Se o serviço está ativo e acessível apenas na rede de laboratório.
- Como o serviço registra falhas e se aplica limite, atraso ou bloqueio de tentativas.
- Como senhas fracas e reutilizadas ampliam o risco.
- Como MFA, rate limiting, bloqueio progressivo, senhas únicas e monitoramento reduzem o risco.

## Resultado e evidências

Preencha `evidence/report-template.md` após executar o laboratório. Inclua capturas próprias, sem dados pessoais, mostrando apenas o IP host-only, a versão da ferramenta e as tentativas fictícias. Não registre credenciais reais. Nenhuma captura ou resultado foi fabricado neste pacote.

## Mitigações recomendadas

1. Exigir senhas longas, únicas e armazenadas com hash resistente e salt.
2. Ativar MFA onde possível.
3. Aplicar rate limiting, atraso progressivo e bloqueio com recuperação segura.
4. Desabilitar serviços sem necessidade e restringir acesso por firewall e rede.
5. Alertar sobre picos de falhas e revisar logs.
6. Evitar respostas de login que revelem se o usuário ou a senha estavam incorretos.

## Referências

- Medusa: <https://github.com/jmk-foofus/medusa>
- Metasploitable 2: <https://docs.rapid7.com/metasploit/metasploitable-2/>
- DVWA: <https://github.com/digininja/DVWA>

## Observação de execução

Este repositório contém documentação e listas de demonstração. O teste real depende das VMs do aluno e ainda precisa ser executado e documentado.
