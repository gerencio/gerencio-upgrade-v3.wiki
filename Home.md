# Gerencio Upgrade

Documentação da versão 3.

## Introdução

O Gerencio Upgrade foi criado com a finalidade de atualizar um serviço para uma imagem docker específica em um ambiente gerenc.io. Todos os parâmetros de ambiente necessários podem ser via parâmetros de linha de comando ou por variáveis de ambiente.

## Começando a usar

O Gerencio Upgrade pode ser usado tanto via linha de comando quanto sendo uma biblioteca importada em alguma aplicação.

### CLI

Instale (de preferência globalmente):
```bash
# com npm
$ sudo npm install -g gerencio-upgrade
# com yarn
$ sudo yarn global add gerencio-upgrade
```

Caso tenha instalado globalmente poderá ser usado de qualquer local com o comando:
```
$ gerencio-upgrade <options>
```

### LIB

Instale como dependência do seu projeto:
```bash
# com npm
$ npm install --save gerencio-upgrade
# com yarn
$ yarn add gerencio-upgrade
```

Importe na sua aplicação:
```javascript
import { deployUpgrade } from 'gerencio-upgrade'
// old js
var deployUpgrade = require('gerencio-upgrade').deployUpgrade
```

## CLI

Veja logo abaixo a sintaxe de uso da CLI. Os parâmetros "--service-name" e "--docker-image" são obrigatórios ao usar a CLI, porém as opções podem ser configuradas também através de variáveis de ambiente.

### Sintaxe de uso

```
gerencio-upgrade --service-name <serviceName> --docker-image <dockerImage> [options]
```

### Opções do CLI

<details>
  <summary>help</summary>
  <p>
    <code>--help</code> (alias: <code>-h</code>)
  </p>
  <p>
    Exibe as opções possíveis e a sintaxe de uso da aplicação.
  </p>
</details>
<details>
  <summary>version</summary>
  <p>
    <code>--version</code> (alias: <code>-v</code>)
  </p>
  <p>
    Exibe a versão atual do Gerencio Upgrade.
  </p>
</details>
<details>
  <summary>service-name</summary>
  <p>
    <code>--service-name</code> (alias: <code>-n</code>)
  </p>
  <p>
    Indica o nome do serviço no gerenc.io.
  </p>
</details>
<details>
  <summary>docker-image</summary>
  <p>
    <code>--docker-image</code> (alias: <code>-d</code>)
  </p>
  <p>
    Indica a imagem docker que irá ser usada pelo serviço e pode ser usada juntamente com a versão (image:versão).
  </p>
</details>
<details>
  <summary>service-upgrade</summary>
  <p>
    <code>--service-upgrade</code> (alias: <code>-k</code>)
  </p>
  <p>
    Indica o nome do serviço no gerenc.io que vai ser executado o upgrade. Normalmente é o pai dos sidekicks.
  </p>
</details>
<details>
  <summary>timeout</summary>
  <p>
    <code>--timeout</code> (alias: <code>-t</code>)
  </p>
  <p>
    Indica o tempo limite para aguardar sem resposta do servidor do gerenc.io.
  </p>
</details>
<details>
  <summary>gerenc-url</summary>
  <p>
    <code>--gerenc-url</code> (alias: <code>-u</code>)
  </p>
  <p>
    Indica a url do gerenc.io.
  </p>
</details>
<details>
  <summary>gerenc-compose-url</summary>
  <p>
    <code>--gerenc-compose-url</code> (alias: <code>-g</code>)
  </p>
  <p>
    Indica a url do compose gerenc.io.
  </p>
</details>
<details>
  <summary>gerenc-stack</summary>
  <p>
    <code>--gerenc-stack</code> (alias: <code>-c</code>)
  </p>
  <p>
    Indica a stack do gerenc.io.
  </p>
</details>
<details>
  <summary>gerenc-access-key</summary>
  <p>
    <code>--gerenc-access-key</code> (alias: <code>-a</code>)
  </p>
  <p>
    Indica a chave de acesso.
  </p>
</details>
<details>
  <summary>gerenc-secret-key</summary>
  <p>
    <code>--gerenc-secret-key</code> (alias: <code>-s</code>)
  </p>
  <p>
    Indica a chave secreta.
  </p>
</details><br>

As opções de configuração do gerenc.io podem ser informadas por variáveis de ambiente ao invés de parâmetros da linha de comando. A relação você encontra na tabela a seguir:

|Variável de ambiente|Parâmetro relacionado|Alias|
|------|------|------|
|GERENCIO_URL|--gerenc-url|-u|
|GERENCIO_ACCESS_KEY|--gerenc-access-key|-a|
|GERENCIO_SECRET_KEY|--gerenc-secret-key|-s|
|GERENCIO_STACK|--gerenc-stack|-c|
|GERENCIO_COMPOSE_URL|--gerenc-compose-url|-g|