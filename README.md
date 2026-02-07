# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Configurando o Projeto React Redux

Antes de executar o comando `npm start`, primeiro é preciso fazer a configuração do mesmo

### Instalando Pacotes

Execute o seguinte comando no terminal

```sh
npm i
```

Logo após terminar de instalar os pacotes do Node, inicie a execução do projeto com o comando `npm start`. Caso houver algum erro do eslint cancele a execução com Ctrl+C e execute no terminal

```sh
npx eslint --fix .
```

### Instalando Json-server

Isso deve corrigir os erros relacionados com o eslint, após corrigido os erros será preciso instalar um pacote do `json-server`, para isso basta executar o comando abaixo no seu terminal

```sh
npm i json-server@0.17.1
```

Depois de instalar o pacote do `json-server` é preciso colocar em execução o mesmo, para isso digite no terminal

```sh
npx json-server db.json --port 4000 --delay 1000
```

### Instalando o Redux

Tendo executado a instalação e execução do `json-server`, agora só falta instalar o pacote Redux do React, abra o terminal e digite o seguinte comando

```sh
npm i --save react-redux @reduxjs/toolkit
```
