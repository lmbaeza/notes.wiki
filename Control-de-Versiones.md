# Git

### Documentación Interesante

- [Atlassian Git Cheatsheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

### Cambiar la configuración 

```shell
git config --global user.name "Nombre"
git config --global user.email "example@email.com"
```

### Git usando SSH

```shell
ssh-agent bash -c 'ssh-add ~/.ssh/Github; git push -u origin feature'
```

### Clonar un branch especifico

```shell
git clone --single-branch --branch NOMBRE_DEL_BRANCH https://github.com/lmbaeza/git.git
```