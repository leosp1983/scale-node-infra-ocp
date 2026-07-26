# scale-node-infra-ocp

## Objetivo

Escala os nodes de infra ou da DMZ do OpenShift corporativo e atualiza o pool correspondente no F5, removendo os nodes offline e adicionando os novos. Versão anterior consolidada, que atende os dois casos (`infra` e `dmz`) através do parâmetro `machineset` — mantida como registro histórico; hoje esse fluxo está dividido em dois projetos separados: [infra-ocp-f5](https://gitlab.com/leosp1983/infra-ocp-f5) e [infra-ocp-dmz-f5](https://gitlab.com/leosp1983/infra-ocp-dmz-f5).

## Como funciona

O playbook (`f5.yml`) roda em `jumphost3.example.local` e executa, em sequência:

1. `scale_machineset`: escala o `ingresscontroller` (`default` ou `dmz`) e o `MachineSet` `{{ machineset }}` para `{{ replicas }}`, aguarda os novos nodes ficarem `Running`, ajusta os labels e coleta nome/IP dos nodes mais recentes.
2. `create_node_f5`: cria os novos nodes no F5.
3. `add_member_pool`: adiciona os novos nodes ao pool correspondente (`POOL_OCP_4_INT_Infra_Nodes_CORP_https` para infra, `POOL_OCP_4_INT_3SCALE_CORP_HTTPS` para dmz).
4. `remove_member_pool`: remove do pool correspondente os nodes que estiverem `offline`.

## Requisitos

- Acesso à API do OpenShift corporativo (`ocpdh`) e ao F5 BIG-IP.
- Coleções `community.okd`, `kubernetes.core` e `f5networks.f5_modules`.

## Uso

```bash
ansible-playbook f5.yml --vault-password-file .vault_pass \
  -e machineset=ocpdh-fvr5l-infra -e replicas=3
# ou machineset=ocpdh-fvr5l-dmz
```

## Variáveis

- `machineset`: nome do MachineSet a escalar (`ocpdh-fvr5l-infra` ou `ocpdh-fvr5l-dmz`).
- `replicas`: número de réplicas desejado.
- `usermachine` / `passmachine`: credencial SSH de `jumphost3.example.local` (vault, `group_vars/all.yml`).
- `useropenshift` / `passopenshift`: credencial de acesso à API do OpenShift (vault, `group_vars/all.yml`).
- `userf5` / `passf5`: credencial de acesso ao F5 BIG-IP (vault, `group_vars/all.yml`).

## Segurança

Hostnames internos (`jaen04.orizon.local`, `api.ocpdh.orizon.local`) e o IP de gerência do F5 (`172.22.1.222` → `10.22.1.222`) foram substituídos por valores genéricos, assim como as faixas de IP dos nodes (`172.22.9.*`/`172.22.27.*` → `10.22.9.*`/`10.22.27.*`). O identificador de cluster `ocpdh` foi mantido, por ser apenas um código de ambiente. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.
