# Instalação do Nodejs

# Windows

* [Baixar o executável no site https://nodejs.org/pt](https://nodejs.org/pt)
* [Link do executável do node versão 22.14.0](https://nodejs.org/dist/v22.14.0/node-v22.14.0-arm64.msi)
* [Link do executável do nvm](https://github.com/coreybutler/nvm-windows/releases/download/1.2.2/nvm-setup.exe)
* [Github do projeto NVM](https://github.com/coreybutler/nvm-windows)
* [Video explicativo](https://www.youtube.com/live/scONPtH7fQ4?si=_8teDjnIwbKSAavy)

[![video explicativo](https://img.youtube.com/vi/scONPtH7fQ4/0.jpg)](https://www.youtube.com/live/scONPtH7fQ4?si=_8teDjnIwbKSAavy)



# MacOs

* [Baixar o pacote no site https://nodejs.org/en](https://nodejs.org/dist/v22.14.0/node-v22.14.0.pkg)
* [Github do projeto NVM]()

#### Comando para instalar o NVM
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash
```

#### Copiar o comando abaixo para o arquivo de configuração do seu terminal ( ~/.bashrc, ~/.bash_profile, ~/.zshrc, ou ~/.profile )
```shell
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

#### Comandos NVM
1. nvm ls-remote - [ lista todas as versões do node disponíveis ]
2. nvm install node - [ instala a última versão lts do node ]
3. nvm install 20.19.0 - [ instala uma versão especifica do node, neste exemplo a versão 20.19.0 ]


* [video explicativo](https://www.youtube.com/watch?v=MjmP3i5TIQQ)

[![video explicativo](https://img.youtube.com/vi/MjmP3i5TIQQ/0.jpg)](https://www.youtube.com/watch?v=MjmP3i5TIQQ)


### Caso encontre o problema na instalação do NVM como eu:
1. Comando de terminal pronto: xcode-select --install
2. Abra Configurações > Geral > Atualização de Software
3. Execute o comando, siga o prompt para instalar e ele aparecerá durante o download

![](https://github.com/jonasbfranco/notes/blob/main/img/Update-Xcode.png)

1. Inicie a atualização na Atualização de Software
2. Espere finalizar a instalação

![](https://github.com/jonasbfranco/notes/blob/main/img/Update-End.png)



# Linux
* Instalar pelo script disponível no site [https://nodejs.org/pt](https://nodejs.org/en/download), para sua distribuição.
* Por este link acima você vai instalar o NVM (Node Version Manager), mas já deixei o script abaixo para facilitar sua vida 😃✌🏼🚀.

```shell
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 22

# Verify the Node.js version:
node -v # Should print "v22.14.0".
nvm current # Should print "v22.14.0".

# Verify npm version:
npm -v # Should print "10.9.2".

```


* [video explicativo](https://www.youtube.com/live/L0o5P4ON9Fc?si=sh9XqU8ZUACp1fIV)

[![video explicativo](https://img.youtube.com/vi/L0o5P4ON9Fc/0.jpg)](https://www.youtube.com/live/L0o5P4ON9Fc?si=sh9XqU8ZUACp1fIV)

