Você pode iniciar instalando os pacotes iniciais dentro de um ambiente de sua preferência (virtualenv, conda, etc)\
Pacotes necessários:
- **SQLAlchemy**, the library to connect to database
- **Flask**, the library to build APIs
- **Psycopg2**, PostgreSQL Database adapter for python

Para instalar através do pip, faça:
- `pip install SQLAlchemy Flask psycopg2-binary`

Para instalar através do conda, faça:
- `conda install SQLAlchemy Flask psycopg2-binary`

Observe que as versões atuais sendo usadas são:
- Python == 3.11.*
- SQLAlchemy == 2.0.13
- Flask == 2.3.2
- Psycopg2 == 2.9.3

Referências:
- [Dockerize a Django, React, and Postgres application with docker and docker-compose | by Anjal Bam](https://dev.to/anjalbam/dockerize-a-django-react-and-postgres-application-with-docker-and-docker-compose-by-anjal-bam-e0a)
  - [Github repo](https://github.com/AnjalBam/django-react-postgres-docker)