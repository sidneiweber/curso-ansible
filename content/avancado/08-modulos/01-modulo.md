+++
title = "Escrevendo um módulo"
weight = 1
description = "Um módulo Python idempotente com AnsibleModule, check mode, diff e documentação."
+++

Um módulo é um programa que recebe parâmetros em JSON, faz o trabalho no managed node e
devolve JSON. O Ansible fornece a classe `AnsibleModule`, que cuida da validação dos
parâmetros, do check mode e da saída.

## Quando não há módulo

Antes de escrever código, confirme que o módulo não existe mesmo (`ansible-doc -l` e a
documentação das collections, que ganham módulos novos a cada versão). Se não existir, mas
houver uma **ferramenta de linha de comando**, use `command` e acrescente você mesmo a
idempotência, em três passos:

1. **Consulte** o estado atual, de preferência com saída em JSON.
2. **Interprete** a resposta.
3. **Altere** somente se for preciso.

O exemplo cria uma interface de rede do tipo *dummy* com o comando `ip`:

```yaml
- name: Garante a interface dummy0
  hosts: web
  become: true
  gather_facts: false
  vars:
    interface: dummy0

  tasks:
    - name: Lista as interfaces
      ansible.builtin.command: ip -j link show
      register: links
      changed_when: false
      check_mode: false      # só lê, então pode rodar também com --check

    - name: Cria a interface, se ainda não existir
      ansible.builtin.command:
        argv: [ip, link, add, "{{ interface }}", type, dummy]
      when: interface not in (links.stdout | from_json | map(attribute='ifname'))
```

Na primeira execução a interface é criada (`changed`); na segunda, a tarefa é pulada
(`skipping`). O `argv` passa cada argumento separado, sem problemas com aspas e espaços.

### Cuidado com os filtros da ferramenta

Em vez de listar tudo, muitas ferramentas permitem consultar um objeto só. O comportamento
quando ele **não existe** varia: algumas devolvem uma lista vazia, outras terminam com
erro. O `ip` é do segundo tipo, então a tarefa precisa separar o "não existe" das outras
falhas:

```yaml
    - name: Consulta só a interface
      ansible.builtin.command:
        argv: [ip, -j, link, show, dev, "{{ interface }}"]
      register: consulta
      changed_when: false
      check_mode: false
      failed_when:
        - consulta.rc != 0
        - "'does not exist' not in consulta.stderr"

    - name: Cria a interface, se ainda não existir
      ansible.builtin.command:
        argv: [ip, link, add, "{{ interface }}", type, dummy]
      when: consulta.rc != 0
```

{{% notice warning %}}
Não troque a condição por `failed_when: false`: erros de permissão, de credencial ou de
digitação passariam como "o objeto não existe".
{{% /notice %}}

O mesmo padrão vale para CLIs de nuvem, como a `aws`. Para estruturas JSON mais profundas,
veja o filtro `json_query` em [Jinja2]({{% relref "/playbooks/03-templates/01-jinja2" %}}).

## Quando escrever um módulo

- A mesma combinação de `command` + `register` + `changed_when` se repete em vários lugares.
- É preciso consultar uma API ou um formato de arquivo que nenhum módulo suporta.
- A lógica em YAML/Jinja ficou ilegível.

## O exemplo: módulo `motd_linha`

Garante que uma mensagem exista (ou não) no `/etc/motd`, com prioridade de ordenação.
Crie `library/motd_linha.py` ao lado do playbook (ou `plugins/modules/` em uma collection):

```python
#!/usr/bin/python
# -*- coding: utf-8 -*-

DOCUMENTATION = r"""
module: motd_linha
short_description: Gerencia mensagens no /etc/motd
description:
  - Garante que uma mensagem esteja presente ou ausente no arquivo de motd.
options:
  mensagem:
    description: Texto da mensagem.
    type: str
    required: true
  state:
    description: Se a mensagem deve existir.
    type: str
    choices: [present, absent]
    default: present
  path:
    description: Arquivo a gerenciar.
    type: path
    default: /etc/motd
author: Sidnei Weber
"""

EXAMPLES = r"""
- name: Aviso de manutenção
  motd_linha:
    mensagem: "Manutenção programada: sábado, 22h"
"""

RETURN = r"""
linhas:
  description: Conteúdo final do arquivo, linha a linha.
  type: list
  returned: always
"""

import os

from ansible.module_utils.basic import AnsibleModule


def ler_linhas(path):
    if not os.path.exists(path):
        return []
    with open(path, encoding="utf-8") as f:
        return f.read().splitlines()


def main():
    module = AnsibleModule(
        argument_spec=dict(
            mensagem=dict(type="str", required=True),
            state=dict(type="str", choices=["present", "absent"], default="present"),
            path=dict(type="path", default="/etc/motd"),
        ),
        supports_check_mode=True,
    )

    mensagem = module.params["mensagem"]
    state = module.params["state"]
    path = module.params["path"]

    antes = ler_linhas(path)
    depois = list(antes)

    if state == "present" and mensagem not in depois:
        depois.append(mensagem)
    elif state == "absent" and mensagem in depois:
        depois = [linha for linha in depois if linha != mensagem]

    changed = antes != depois
    resultado = dict(changed=changed, linhas=depois)

    if module._diff:
        resultado["diff"] = dict(
            before="\n".join(antes) + "\n",
            after="\n".join(depois) + "\n",
            before_header=path,
            after_header=path,
        )

    if changed and not module.check_mode:
        try:
            with open(path, "w", encoding="utf-8") as f:
                f.write("\n".join(depois) + "\n")
        except OSError as e:
            module.fail_json(msg=f"Erro ao gravar {path}: {e}", **resultado)

    module.exit_json(**resultado)


if __name__ == "__main__":
    main()
```

Os pontos que tornam o módulo um **bom** módulo:

| Prática | No código |
|---|---|
| **Idempotência** | Lê o estado atual e só escreve se `antes != depois`. |
| **`changed` correto** | Calculado a partir da comparação, não fixo. |
| **Check mode** | `supports_check_mode=True` e nada é gravado quando `module.check_mode`. |
| **Diff** | Preenche `diff` quando executado com `--diff`. |
| **Erros claros** | `fail_json(msg=...)` em vez de deixar a exceção estourar. |
| **Documentação** | `DOCUMENTATION`, `EXAMPLES` e `RETURN` — lidos pelo `ansible-doc`. |

## Usando

```yaml
- name: Mensagens do sistema
  hosts: all
  become: true
  tasks:
    - name: Aviso de manutenção
      motd_linha:
        mensagem: "Manutenção programada: sábado, 22h"

    - name: Remove aviso antigo
      motd_linha:
        mensagem: "Servidor em migração"
        state: absent
```

```bash
ansible-doc -M library motd_linha
ansible-playbook motd.yml --check --diff
```

## Testando rapidamente

O módulo pode ser executado direto no control node, passando os argumentos em JSON:

```bash
echo '{"ANSIBLE_MODULE_ARGS": {"mensagem": "teste", "path": "/tmp/motd"}}' > args.json
python3 library/motd_linha.py args.json
```

```json
{"changed": true, "linhas": ["teste"], "invocation": {"module_args": {...}}}
```

Execute de novo: `"changed": false`.

{{% notice tip %}}
Em uma collection, os testes vão em `tests/unit/` (pytest) e `tests/integration/`, e são
executados com `ansible-test units` e `ansible-test integration`.
{{% /notice %}}
