# Executar apenas o docker do Frontend
- Certifique-se que está na pasta frontend
```
cd frontend
```
- Para criar a imagem a partir do Dockerfile
```
docker build -t frontend:latest .
```
- Inicie um novo container, com nome _teste_software-frontend_ na porta 8000, a partir da imagem criada anteriormente. O container é automaticamente deletado depois da execução ser finalizada. A aplicação estará disponível no endereço local `127.0.0.1:8000`:
```
docker run --rm -d --name teste_software-frontend -p 8000:8000 frontend:latest
```
- Se o container já foi criado:
```
docker start teste_software-frontend
```
- Para parar o container:
```
docker stop teste_software-frontend
```
- Para remover o container:
```
docker rm teste_software-frontend
```