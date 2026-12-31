+++
title = "AWX, Semaphore e execution environments"
weight = 4
description = "Executando Ansible como serviço: interface web, agendamentos, permissões e ambientes de execução padronizados."
+++

Rodar playbooks do notebook de alguém funciona até a equipe crescer. Aí surgem as perguntas:
**quem** executou o quê, **quando**, com qual versão do código? Quem pode rodar em produção?
Onde ficam as credenciais?

## AWX e Ansible Automation Platform

O **AWX** é o projeto de código aberto por trás do **Red Hat Ansible Automation Platform**
(AAP). Oferece:

- interface web e API REST para executar playbooks;
- **projetos** ligados a repositórios Git (sempre a versão do *commit* certo);
- **credenciais** guardadas de forma segura — quem executa não vê as senhas;
- **permissões** por equipe, inventário e *job template*;
- **agendamentos** e **workflows** (playbook A, se der certo B, senão C);
- histórico completo e logs de cada execução;
- formulários (*surveys*) para quem não usa terminal.

O AWX é instalado em Kubernetes pelo **AWX Operator** (um k3s em uma VM resolve para laboratório).

### Disparando um job pela API

Tudo o que a interface faz também está na API, o que permite que um pipeline ou um sistema
de chamados execute um *job template*.

1. No AWX, abra **Users** → seu usuário → aba **Tokens** → **Add** e crie um token com
   escopo **Write**. Ele é exibido **uma única vez**.
2. No *job template*, marque **Prompt on launch** no campo **Variables**, se for enviar
   variáveis.
3. Anote o ID do template, que aparece na URL (`/templates/job_template/7/details`).

```bash
#!/usr/bin/env bash
# disparar.sh: rode com "bash disparar.sh"
set -eo pipefail

AWX_URL=http://awx.curso.lan        # ajuste para o endereço do seu AWX
read -rsp "Token: " AWX_TOKEN; echo

# dispara o job template 7 e guarda o ID do job criado
JOB=$(curl -sS --fail-with-body -X POST "$AWX_URL/api/v2/job_templates/7/launch/" \
  -H "Authorization: Bearer $AWX_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"extra_vars": {"versao": "1.4.0"}}' | jq -r '.job')

# espera terminar: successful, failed, error ou canceled
while true; do
  STATUS=$(curl -sS --fail-with-body "$AWX_URL/api/v2/jobs/$JOB/" \
    -H "Authorization: Bearer $AWX_TOKEN" | jq -r '.status')
  echo "job $JOB: $STATUS"
  case $STATUS in
    successful) break ;;
    new|pending|waiting|running) sleep 5 ;;
    *) exit 1 ;;
  esac
done

# mostra a saída
curl -sS "$AWX_URL/api/v2/jobs/$JOB/stdout/?format=txt" -H "Authorization: Bearer $AWX_TOKEN"
```

{{% notice warning %}}
Sem o **Prompt on launch** (ou um *survey* com essas variáveis), o AWX **ignora** os
`extra_vars` e executa o job assim mesmo. Confira o campo `ignored_fields` da resposta.
{{% /notice %}}

{{% notice info "Versão" %}}
Os exemplos valem para o AWX **24.6.1** (AWX Operator 2.19.1). O código em desenvolvimento
do AWX já não tem esses tokens, e o Ansible Automation Platform 2.5 ou mais novo usa outros
endereços de API. Confira a documentação da sua versão.
{{% /notice %}}

### Workflows

Um **workflow** encadeia *job templates* e decide o próximo passo pelo resultado do
anterior. Exemplo de implantação com volta automática:

```text
Start ──▶ backup ──(On Success)──▶ deploy ──(On Failure)──▶ rollback
```

1. Crie os *job templates* `backup`, `deploy` e `rollback`.
2. Em **Templates** → **Add** → **Add workflow template**, dê o nome `implantacao` e salve.
3. No editor visual, clique em **Start** e escolha `backup`.
4. No nó `backup`, adicione um nó `deploy` com a condição **On Success**.
5. No nó `deploy`, adicione um nó `rollback` com a condição **On Failure**.
6. Clique em **Save** e execute o workflow.

A terceira condição, **Always**, serve para passos que rodam com qualquer resultado, como
uma notificação. Um nó do tipo **Approval**, entre `backup` e `deploy`, pausa o workflow até
alguém aprovar. Pela API, o disparo é em `/api/v2/workflow_job_templates/<id>/launch/`.

## Alternativas mais leves

- **[Semaphore UI](https://semaphoreui.com/)**: interface web simples, um binário ou container
  (veja o [passo a passo](#semaphore-ui-na-prática) abaixo).
- **CI/CD** (GitHub Actions, GitLab CI, Jenkins): para muitas equipes, o pipeline já é a
  "plataforma de automação" — com histórico, aprovações e segredos.
- **`ansible-pull` + cron/systemd timer**: cada host baixa o repositório e se configura
  sozinho, invertendo o modelo para *pull*.

```bash
ansible-pull -U https://github.com/minha-org/config-estacoes.git local.yml
```

## Semaphore UI na prática

O Semaphore é bem mais leve que o AWX e cabe no laboratório. A edição *Community* é gratuita
e de código aberto (licença MIT); recursos como LDAP e OIDC fazem parte dos
[planos pagos](https://semaphoreui.com/pricing/). Aqui ele vai rodar na `ansible01` e
executar o [projeto web]({{% relref "/playbooks/06-projeto-web" %}}).

### Preparando

Instale o Docker e crie uma chave SSH **exclusiva** para o Semaphore, que possa ser revogada
sem afetar a sua:

```bash
sudo apt install -y docker.io docker-compose

ssh-keygen -t ed25519 -f ~/.ssh/semaphore -N "" -C semaphore
cd ~/ansible
ansible all -b -m ansible.posix.authorized_key \
  -a "user=ansible key='{{ lookup('file', '~/.ssh/semaphore.pub') }}'"
```

Declare as collections do projeto, para o Semaphore instalá-las antes de executar:

```yaml
# ~/ansible/collections/requirements.yml
collections:
  - name: ansible.posix
  - name: community.general
  - name: community.mysql
```

Em um diretório separado do projeto, guarde as chaves dos hosts e os segredos:

```bash
mkdir -p ~/semaphore && cd ~/semaphore
ssh-keyscan -t ed25519 192.168.56.21 192.168.56.22 192.168.56.31 > known_hosts

cat > .env <<EOF
SEMAPHORE_ADMIN_PASSWORD=$(openssl rand -base64 18)
SEMAPHORE_ACCESS_KEY_ENCRYPTION=$(head -c32 /dev/urandom | base64)
EOF
chmod 600 .env
```

{{% notice warning %}}
A `SEMAPHORE_ACCESS_KEY_ENCRYPTION` criptografa as credenciais guardadas no Semaphore.
Se ela for perdida, as credenciais não podem ser recuperadas. Não versione o `.env`.
{{% /notice %}}

### Subindo o container

```yaml
# ~/semaphore/compose.yaml
services:
  semaphore:
    image: semaphoreui/semaphore:v2.20.23
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      SEMAPHORE_DB_DIALECT: sqlite
      SEMAPHORE_DB_PATH: /var/lib/semaphore
      SEMAPHORE_ADMIN: admin
      SEMAPHORE_ADMIN_NAME: Admin
      SEMAPHORE_ADMIN_EMAIL: admin@curso.lan
      SEMAPHORE_ADMIN_PASSWORD: ${SEMAPHORE_ADMIN_PASSWORD}
      SEMAPHORE_ACCESS_KEY_ENCRYPTION: ${SEMAPHORE_ACCESS_KEY_ENCRYPTION}
      ANSIBLE_HOST_KEY_CHECKING: "True"
    volumes:
      - semaphore-data:/var/lib/semaphore
      - ${PROJETO}:/projeto:ro
      - ./known_hosts:/etc/ssh/ssh_known_hosts:ro

volumes:
  semaphore-data:
```

```bash
echo "PROJETO=$HOME/ansible" >> .env
sudo docker compose up -d
grep ADMIN_PASSWORD .env        # senha do usuário admin
```

Acesse `http://192.168.56.10:3000`. No laboratório o acesso é por HTTP; em produção, coloque
o Semaphore atrás de um proxy com TLS.

### Configurando o projeto

| Menu | Ação | Preenchimento |
|---|---|---|
| Seletor de projeto, no topo da barra lateral | **New Project** | *Project Name*: `curso` |
| **Key Store** | **New Key** | *Type*: `SSH Key`; *Username*: `ansible`; *Private Key*: conteúdo de `~/.ssh/semaphore` |
| **Key Store** | **New Key** | *Type*: `None` (para o repositório local) |
| **Repositories** | **New Repository** | *URL or path*: `/projeto`; *Access Key*: a chave `None` |
| **Inventory** | **New Inventory** | *Type*: `Static`; conteúdo do `inventory.ini`; *User Credentials*: a chave SSH |
| **Variable Groups** | **New Variable Group** | Nome `vazio`, conteúdo `{}` |
| **Task Templates** | **New Template** → **Ansible Playbook** | *Playbook*: `site.yml`; selecione o repositório, o inventário e o grupo de variáveis |

Abra o *template*, clique em **Run** e acompanhe a aba de log até o `PLAY RECAP`.

{{% notice tip "Git de verdade" %}}
O caminho local é prático para o laboratório. Em uma equipe, aponte o repositório para o
Git (`https://` ou `ssh://`), para que cada execução use o que foi revisado e *commitado*.
{{% /notice %}}

### Exercícios

1. Execute o *template* duas vezes. A segunda termina com `changed=0`?
2. Altere `mariadb_max_connections` e execute com *Dry Run* e *Diff* ligados. O que mudaria?
3. Crie um agendamento diário e consulte o histórico de execuções.

## Execution environments

Diferenças de versão do Ansible, das collections e das bibliotecas Python entre máquinas
causam o clássico "na minha máquina funciona". Um **execution environment** (EE) é uma
**imagem de container** com tudo isso fixado:

```yaml
# execution-environment.yml
version: 3
images:
  base_image:
    name: quay.io/fedora/fedora:42
dependencies:
  ansible_core:
    package_pip: ansible-core==2.19.*
  ansible_runner:
    package_pip: ansible-runner
  galaxy: requirements.yml
  python:
    - pywinrm
    - pymysql
```

```bash
pipx install ansible-builder ansible-navigator
ansible-builder build -t registry.curso.lan/ee-infra:1.0
ansible-navigator run playbooks/site.yml --eei registry.curso.lan/ee-infra:1.0 -m stdout
```

O mesmo EE roda no notebook (via `ansible-navigator`), no CI e no AWX — exatamente o
mesmo ambiente em todo lugar.
