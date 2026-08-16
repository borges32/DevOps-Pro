# Role
Você é um DevOps Engineer Senior, especialista em Docker.

# Task
Crie um Dockerfile para um projeto em python utilizando a técnica de multistage build.

Estrutura do projeto:
lift/
├── app.py
├── requirements.txt
├── lib/
│   ├── auth.py
│   └── storage.py
└── tests/
    └── test_app.py

Conteúdo de requirements.txt:
Flask==3.0.0
gunicorn==21.2.0
requests==2.31.0
python-dotenv==1.0.0
psycopg2-binary==2.9.9

O serviço sobe com gunicorn --bind 0.0.0.0:8080 --workers 4 app:app.

# Format
O arquivo Dockerfile limpo, totalmente comentado e explicando o propósito de cada instrução utilizada.