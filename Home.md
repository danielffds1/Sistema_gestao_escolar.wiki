# Documentação do sistema de Gestão Escolar

Para configurar o Backend:
- [Configuração inicial](Instalação-e-configuração-inicial-do-Backend)
- [Executar o web app](Executar-webapp-Backend)

---
Para rodar o Backend e o Frontend
- [Executar web app completo](Executar-web-app-completo)
---
## TODO
Para configurar o Frontend:
- [Configuração inicial](Instalação-e-configuração-inicial-do-Frontend)
- [Executar o web app](Executar-webapp-Frontend)

---
# Para rodar a aplicação completa
- Certifique-se que está na pasta raiz
- Primeiro, construa os containers do banco de dados, backend e frontend
```docker
docker compose build
```
- Depois de terminar a construção, execute a aplicação
```docker
docker compose up
```
- A aplicação estará disponível no endereço [`localhost:3000`](http://localhost:3000)

# Para rodar apenas o backend, sem frontend
```docker
docker compose up --build db backend
```