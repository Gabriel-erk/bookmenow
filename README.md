# BookMeNow

O **BookMeNow** é um projeto desenvolvido com o objetivo de conectar pessoas a prestadores de serviços, permitindo a divulgação e consulta de serviços organizados por categorias.

O projeto é composto por uma aplicação web desenvolvida em Laravel, responsável pelo gerenciamento das informações, uma API REST para comunicação entre as aplicações e um aplicativo mobile desenvolvido em Flutter.

## Funcionalidades

### Aplicação Web
- Página inicial para apresentação e consulta dos serviços cadastrados.
- Página institucional sobre o projeto.
- Sistema de autenticação para acesso administrativo.
- Dashboard administrativo.
- Gerenciamento de usuários (CRUD).
- Gerenciamento de categorias (CRUD).
- Gerenciamento de serviços (CRUD).
- Cadastro e atualização de imagens dos serviços e categorias.
- Armazenamento de informações como preço, descrição, endereço e contato dos prestadores.

### API REST
A API permite a comunicação entre o backend Laravel e o aplicativo mobile.

Principais funcionalidades:
- Autenticação de usuários.
- Geração de tokens de acesso utilizando Laravel Sanctum.
- Consulta, cadastro, atualização e exclusão de serviços.
- Consulta, cadastro, atualização e exclusão de categorias.
- Envio e gerenciamento de imagens.
- Retorno de informações no formato JSON.

### Aplicativo Mobile
Desenvolvido com Flutter, o aplicativo possui:
- Tela de login.
- Autenticação integrada à API.
- Consulta dos serviços cadastrados.
- Exibição de informações dos serviços, como título, valor, contato e imagem.
- Comunicação com o backend por meio de requisições HTTP.

## Tecnologias utilizadas

**Backend**
- PHP 8.2+
- Laravel 11
- Laravel Sanctum
- Eloquent ORM
- SQLite (configuração padrão do ambiente)

**Frontend Web**
- HTML5
- CSS3
- JavaScript
- Blade

**Aplicativo Mobile**
- Flutter
- Dart
- Provider
- HTTP

**Ferramentas**
- Composer
- Git
- Android Studio

## Estrutura do projeto

```text
bookmenow/
│
├── fullstack/
│   ├── app/
│   │   ├── Http/
│   │   │   └── Controllers/
│   │   │       └── Api/
│   │   └── Models/
│   │
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   │
│   ├── public/
│   ├── resources/
│   │   └── views/
│   ├── routes/
│   │   ├── api.php
│   │   └── web.php
│   └── composer.json
│
└── mobile/
    ├── android/
    ├── ios/
    ├── lib/
    │   ├── controller/
    │   ├── model/
    │   ├── view/
    │   └── main.dart
    └── pubspec.yaml
```

## Como executar o projeto

### 1. Backend — Laravel

Entre na pasta do backend:

```bash
cd fullstack
```

Instale as dependências:

```bash
composer install
```

Crie o arquivo de configuração do ambiente:

```bash
cp .env.example .env
```

Gere a chave da aplicação:

```bash
php artisan key:generate
```

Execute as migrations e os seeders:

```bash
php artisan migrate --seed
```

Crie o link simbólico para os arquivos armazenados:

```bash
php artisan storage:link
```

Inicie o servidor:

```bash
php artisan serve
```

Por padrão, a aplicação ficará disponível em:

```text
http://127.0.0.1:8000
```

**Observação:** o arquivo `.env.example` utiliza SQLite como configuração inicial do banco de dados. Caso queira utilizar outro banco, configure as variáveis de conexão no arquivo `.env`.

### 2. Aplicativo Mobile — Flutter

Em outro terminal, entre na pasta do aplicativo:

```bash
cd mobile
```

Instale as dependências:

```bash
flutter pub get
```

Antes de executar o aplicativo, configure o endereço da API nos arquivos:

- `lib/controller/autenticacao_controller.dart`
- `lib/controller/servico_controller.dart`

Atualmente, os endereços da API estão definidos diretamente no código. Altere-os para o endereço IP e a porta correspondentes ao ambiente em que o backend está sendo executado.

Depois, execute:

```bash
flutter run
```

**Importante:** se estiver utilizando um dispositivo físico, ele precisa conseguir acessar o servidor pela rede. O endereço `127.0.0.1` no celular aponta para o próprio dispositivo, não para o computador.

## Endpoints da API

As rotas estão definidas em `fullstack/routes/api.php`.

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/login` | Autenticação |
| POST | `/api/logout` | Encerrar sessão |
| GET | `/api/servicos` | Listar serviços |
| POST | `/api/servicos` | Cadastrar serviço |
| GET | `/api/servicos/visualizar/{id}` | Consultar serviço |
| PUT | `/api/servicos/atualizar/{id}` | Atualizar serviço |
| DELETE | `/api/servicos/deletar/{id}` | Excluir serviço |
| GET | `/api/categorias` | Listar categorias |
| POST | `/api/categorias` | Cadastrar categoria |
| GET | `/api/categorias/visualizar/{id}` | Consultar categoria |
| PUT | `/api/categorias/atualizar/{id}` | Atualizar categoria |
| DELETE | `/api/categorias/deletar/{id}` | Excluir categoria |

## Objetivos de aprendizagem

O desenvolvimento do BookMeNow proporcionou a aplicação prática de conceitos importantes do desenvolvimento de software, como:

- Desenvolvimento de aplicações web utilizando Laravel.
- Organização de projetos utilizando o padrão MVC.
- Criação e consumo de APIs REST.
- Manipulação de dados com Eloquent ORM.
- Implementação de operações CRUD.
- Autenticação e gerenciamento de tokens com Laravel Sanctum.
- Integração entre aplicações desenvolvidas em diferentes tecnologias.
- Desenvolvimento de interfaces mobile com Flutter.
- Gerenciamento de estado utilizando Provider.
- Comunicação entre aplicações por meio de requisições HTTP.

---

**BookMeNow** — Conectando pessoas a serviços.
