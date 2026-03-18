* 🐳 Proxy Reverso com Nginx & Docker

Status: ![Concluído](https://img.shields.io/badge/Status-Concluído-brightgreen)

* 📖 Sobre o Projeto
Este projeto consiste na construção de um ambiente containerizado utilizando Docker para configurar um **Proxy Reverso**. O objetivo principal é gerenciar o tráfego de dois serviços distintos (Site 1 e Site 2) através de um único servidor Nginx, permitindo que cada serviço seja acessado por portas específicas de forma organizada.

* 🛠️ Tecnologias Utilizadas
Para a construção desta infraestrutura, foram utilizadas as seguintes ferramentas:

* ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
* ![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
* ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
* ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

* ⚙️ Como funciona?
O sistema é dividido em três containers principais que se comunicam em uma rede interna:

* **Proxy Reverso (Nginx):** Atua como a porta de entrada. Ele recebe as requisições nas portas externas e as redireciona para o serviço correto usando a diretiva `proxy_pass`.
* **Serviço A (Site 1):** Container rodando um servidor web leve com o Portfólio Dark.
* **Serviço B (Site 2):** Container rodando o espelho da aba de Repositórios do GitHub.

Ao acessar `localhost:8080`, o Nginx identifica a porta e busca o conteúdo dentro do container do **Serviço A**. O mesmo ocorre com a porta `8081` para o **Serviço B**.

* 📋 Pré-requisitos
Antes de rodar, você precisará de:

* **Docker** instalado na máquina.
* **Docker Compose** (incluso nas versões recentes do Docker Desktop ou instalado via plugin no Linux).

* 🚀 Como executar
1.  Clone este repositório:
    ```bash
    git clone [https://github.com/GustavoDev86-Hub/projeto-nginx.git](https://github.com/GustavoDev86-Hub/projeto-nginx.git)
    ```
2.  Navegue até a pasta:
    ```bash
    cd projeto-nginx
    ```
3.  Suba a infraestrutura:
    ```bash
    docker compose up -d
    ```

* 📍 Endereços de Acesso
* **Portfólio Profissional:** [http://localhost:8080](http://localhost:8080)
* **Lista de Repositórios:** [http://localhost:8081](http://localhost:8081)

---
Desenvolvido com foco em infraestrutura e redes por [Gustavo Viana](https://github.com/GustavoDev86-Hub) 🚀
