# Executar apenas o docker do Backend
- Certifique-se que está na pasta backend
```
cd backend
```
- Para criar a imagem a partir do Dockerfile
```
docker build -t backend:latest .
```
- Inicie um novo container, com nome _django-backend_ na porta 8007, a partir da imagem criada anteriormente. O container é automaticamente deletado depois da execução ser finalizada. A aplicação estará disponível no endereço local `127.0.0.1:8007`:
```
docker run --rm -d --name django-backend -p 8007:8000 backend:latest
```
- Se o container já foi criado:
```
docker start django-backend
```
- Para parar o container:
```
docker stop django-backend
```
- Para remover o container:
```
docker rm django-backend
```