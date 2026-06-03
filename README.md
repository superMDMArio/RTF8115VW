# Askey RTF8115VW Firewall via ASPSH
Este repositório documenta um método prático e eficiente para gerenciar o firewall do modem Askey RTF8115VW (utilizado pela operadora Vivo).

### O Problema
Muitos usuários enfrentam dificuldades frustrantes com este equipamento:

A interface web frequentemente aceita regras que não são aplicadas ao iptables.

As alterações feitas via terminal tradicional são voláteis e perdidas após qualquer reinicialização, já que não são gravadas corretamente na NVRAM.

### A Solução
Descobri que a manipulação do firewall através do ambiente ASPSH (acessado via SSH) permite que as regras sejam integradas corretamente ao firmware. Seguindo os passos deste guia, as configurações de bloqueio e filtragem tornam-se persistentes, mantendo-se ativas mesmo após o reboot do modem.

### O que você encontrará aqui:
Passo a passo para acesso SSH autenticado.
Comandos para criação, listagem e remoção de regras e exceções.
Sintaxe para filtragem por IP, MAC e portas (TCP/UDP).
Procedimento correto para garantir a persistência das configurações via NVRAM.

Nota: Este guia visa ajudar usuários a contornar limitações de software do próprio provedor, garantindo maior controle sobre a sua rede local.

#  Askey RTF8115VW — Firewall via SSH (aspsh)

## 1. Acesso ao equipamento
```teminal
ssh support@192.168.15.1
senha: senha da etiqueta do modem
```
## 3. Entrar no shell
```terminal
sh
```
## 4. Entrar no ambiente ASPSH
```shell
aspsh
```
## 5. Regras e exceções de firewall (fluxo principal)

### 5.1 Regra base (OBRIGATÓRIO — recomendado)
```aspsh
set firewall_rule add name=teste interface=wan type=out default_action=permit
```
### Significado dos elementos da regra
```code
name=teste → nome da regra (identificador interno)
interface=wan → interface de saída (internet)
type=out → tráfego de saída
default_action=permit → permite tudo por padrão (modelo seguro)
```
### Ver regras ativas
```aspsh
show firewall_rule
```
## 6. Exceções de firewall (bloqueios e filtros)

### 6.1 Estrutura base de exceção
```aspsh
set firewall_exception add rule_name=teste action=drop protocol=all originator_id=MAC destination_ip=IP_ALVO
```
### Significado dos elementos da exceção
```code
rule_name=teste → regra base onde a exceção será aplicada
action=drop → nega a conexão
permit → permite conexão (quando usado no lugar de drop)
protocol=all/tcp/udp → tipo de tráfego filtrado
originator_id=MAC → MAC do equipamento alvo da regra
destination_ip=IP_ALVO → IP externo alvo do bloqueio/liberação
```
### 6.2 Bloquear por IP (O endereço mac não pode estar em caixa alta)
```aspsh
set firewall_exception add rule_name=teste action=drop protocol=all originator_id=MAC destination_ip=IP_ALVO
```
### Exemplo:
```aspsh
set firewall_exception add rule_name=teste action=drop protocol=all originator_id=00:00:00:00:00:00 destination_ip=0.0.0.0
```
### 6.3 Bloquear por porta TCP (O endereço mac não pode estar em caixa alta)
```aspsh
set firewall_exception add rule_name=teste action=drop protocol=tcp originator_id=MAC destination_start_port=PORT destination_end_port=PORT
```
### Exemplo:
```aspsh
set firewall_exception add rule_name=teste action=drop protocol=tcp originator_id=00:00:00:00:00:00 destination_start_port=0000 destination_end_port=0000
```
### 6.4 Bloquear por porta UDP (mais comum nesse cenário) (O endereço mac não pode estar em caixa alta)
```aspsh
set firewall_exception add rule_name=teste action=drop protocol=udp originator_id=MAC destination_start_port=PORT destination_end_port=PORT
```
### Exemplo:
```aspsh
set firewall_exception add rule_name=teste action=drop protocol=udp originator_id=00:00:00:00:00:00 destination_start_port=0000 destination_end_port=0000
```
### Ver exceções aplicadas
```aspsh
show firewall_exception
```
## 7. Gerenciamento de regras

### Remover regra
```aspsh
set firewall_rule delete name=teste
```
### Remover exceção específica (O endereço mac não pode estar em caixa alta)
```aspsh
set firewall_exception delete rule_name=teste originator_id=MAC protocol=UDP
```
### Exemplo:
```aspsh
set firewall_exception delete rule_name=teste originator_id=00:00:00:00:00:00 protocol=UDP
```
## 8. MAC filtering (opcional)

### Bloquear MAC (O endereço mac não pode estar em caixa alta)
```aspsh
add mac_blocked MAC
```
### Exemplo:
```aspsh
add mac_blocked 00:00:00:00:00:00
```
### Remover MAC bloqueado (O endereço mac não pode estar em caixa alta)
```aspsh
remove mac_blocked MAC
```
### Exemplo:
```aspsh
remove mac_blocked 00:00:00:00:00:00
```
## 9. Exceção básica (uso avançado — CUIDADO)
```aspsh
set firewall_exception add rule_name=teste action=drop
```
⚠️ Pode afetar tráfego amplo se usado sem filtros (MAC/IP/porta).

## 10. Verificação do sistema

### Ver regras
```aspsh
show firewall_rule
```
### Ver exceções
```aspsh
show firewall_exception
```
## 11. Finalização e salvamento permanente

### Sair do ASPSH
```aspsh
exit
```
### Reiniciar modem (SALVA CONFIGURAÇÕES)
```ssh
reboot
```
### Observações importantes
As regras do aspsh podem ficar em memória até o reboot
O reboot é o que garante persistência real

### Sempre:
aplicar regra
testar funcionamento
confirmar bloqueio/liberação
só então reiniciar
Regra de ouro

Configurou → testou → validou → reboot
