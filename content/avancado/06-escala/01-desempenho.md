+++
title = "Desempenho"
weight = 1
description = "forks, pipelining, ControlPersist, estratégias, cache de facts, async e profiling."
+++

## Medindo primeiro

Antes de otimizar, descubra **onde** está o tempo:

```ini
# ansible.cfg
[defaults]
callbacks_enabled = ansible.posix.profile_tasks, ansible.posix.timer
```

```text
Monday 23 November 2026  10:15:02 -0300 (0:00:00.412)       0:01:47.201 ******
===============================================================================
Instala nginx e PHP ------------------------------------------------------ 41.32s
Baixa e extrai o WordPress ----------------------------------------------- 22.10s
Atualiza o cache do apt -------------------------------------------------- 12.87s
Gathering Facts ---------------------------------------------------------- 4.02s
...
```

## Histórico das execuções com ARA

O `profile_tasks` mostra os tempos da execução atual e eles se perdem no terminal. O
[ARA](https://ara.recordsansible.org/) é um *callback* que grava cada execução (plays,
tarefas, hosts, resultados e duração) em um banco SQLite, para consultar e comparar depois.

Na `ansible01`, instale o ARA no **mesmo ambiente virtual** do Ansible:

```bash
sudo apt install python3-venv      # se ainda não estiver instalado
python3 -m venv ~/ara-venv
source ~/ara-venv/bin/activate
pip install ansible "ara[server]"

# ativa o callback neste terminal
export ANSIBLE_CALLBACK_PLUGINS="$(python3 -m ara.setup.callback_plugins)"

ansible-playbook -i inventory.ini site.yml    # rode como de costume
```

Consulte pela linha de comando ou pela interface web:

```bash
ara playbook list
ara task list
ara-manage runserver 0.0.0.0:8000    # http://192.168.56.10:8000
```

Por padrão os dados ficam em `~/.ara/server/ansible.sqlite`. Para a interface aceitar
acessos pelo IP da VM, antes do `runserver` defina
`export ARA_ALLOWED_HOSTS="['192.168.56.10']"`.

{{% notice warning %}}
O ARA guarda parâmetros e resultados das tarefas, e a interface não pede senha por padrão.
Use `no_log: true` nas tarefas com segredos e não exponha a porta fora do laboratório.
{{% /notice %}}

## Ajustes de conexão

```ini
[defaults]
forks = 50                     # hosts em paralelo (padrão: 5)

[ssh_connection]
pipelining = True              # menos operações SSH por tarefa
ssh_args = -o ControlMaster=auto -o ControlPersist=60s   # reaproveita conexões
```

`forks` é limitado pela CPU e memória do control node: cada fork é um processo Python.

## Facts

```ini
[defaults]
gathering = smart              # só coleta se não estiver em cache
fact_caching = jsonfile
fact_caching_connection = .cache/facts
fact_caching_timeout = 86400
```

E `gather_facts: false` nas plays que não usam facts.

## Estratégias

| Estratégia | Comportamento |
|---|---|
| `linear` (padrão) | Todos os hosts terminam a tarefa N antes de qualquer um começar a N+1. |
| `free` | Cada host avança no seu ritmo, sem esperar os outros. |
| `host_pinned` | Como `free`, mas mantém cada fork no mesmo host até o fim. |

```yaml
- name: Atualiza estações de trabalho
  hosts: estacoes
  strategy: free
```

## Tarefas longas: async

Para tarefas demoradas (atualizações grandes, backups), rode em segundo plano e consulte depois:

```yaml
- name: Atualiza o sistema em segundo plano
  ansible.builtin.apt:
    upgrade: dist
  async: 3600          # tempo máximo (s)
  poll: 0              # não espera
  register: atualizacao

- name: Outras tarefas enquanto isso...
  ansible.builtin.debug:
    msg: "trabalhando"

- name: Aguarda a atualização terminar
  ansible.builtin.async_status:
    jid: "{{ atualizacao.ansible_job_id }}"
  register: job
  until: job.finished
  retries: 120
  delay: 30
```

## Menos tarefas, menos módulos

- Passe **listas** para módulos que aceitam (`apt: name: [...]`) em vez de `loop`.
- Use `synchronize` em vez de `copy` para muitos arquivos.
- Use `cache_valid_time` no `apt` para não atualizar o cache toda vez.
