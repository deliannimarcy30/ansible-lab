# Laboratorio Ansible con Docker

## Objetivo de la práctica

Crear un laboratorio con dos servidores Linux utilizando Docker y administrarlos mediante Ansible. Se configuraron dos contenedores Ubuntu y se creó un playbook para automatizar tareas de administración en ambos servidores.

## Comando para iniciar los contenedores

```bash
docker compose up -d
```

## Comando para ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Captura de pantalla de la ejecución exitosa del playbook

![Ejecución exitosa del playbook](images/ejecucion-playbook.png)
