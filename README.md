# Cadastro em Python

Estudo inicial de uma aplicação web com Python e Django. A rota raiz está ligada à view `home`, que tenta renderizar o template de usuários.

## Como explorar localmente

Com Python 3.10 ou superior, a partir do clone:

```sh
cd projeto_cad_usuarios
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install "Django~=5.1.0"
python manage.py migrate
python manage.py runserver
```

O servidor local usa http://127.0.0.1:8000/. A configuração foi gerada com Django 5.1 e usa SQLite; o ambiente virtual evita misturar dependências.

## Estado atual

O projeto está incompleto: a aplicação de cadastro ainda não está registrada em `INSTALLED_APPS`, o template `usuarios/home.html` está vazio e não há modelo de usuário próprio nem formulário de cadastro implementado. A rota pode falhar ao procurar o template, portanto iniciar o servidor não equivale a um cadastro funcional.

Use somente para estudo local; a configuração está em modo de depuração e não é adequada para produção.
