# Sistema de Determinantes Sociais - PET SUS

Este projeto é uma aplicação Spring Boot desenvolvida para importar, processar e visualizar dados de determinantes sociais (como Água, Escoamento, Lixo, Renda e Educação) a partir da planilha Excel alimentada pela equipe de saúde.

## Como Executar o Projeto

### Pré-requisitos
*   **Java 17** ou superior instalado.
*   **Maven** instalado.
*   **PostgreSQL** rodando localmente (configurado em `src/main/resources/application.properties`).

### Passos para Rodar
1.  Abra o terminal na pasta raiz do projeto.
2.  Execute o comando para compilar e rodar a aplicação:
    ```bash
    mvn spring-boot:run
    ```
3.  O servidor iniciará na porta **8080**.

## Acesso ao Dashboard de teste

Após iniciar o sistema, você pode acessar a interface visual através do navegador no seguinte endereço:

👉 **[http://localhost:8080/index.html](http://localhost:8080/index.html)**

---

## Documentação da API

A API está centralizada no endpoint base `/determinantes`.

### 1. Upload de Dados
*   **Endpoint:** `POST /determinantes/upload`
*   **Parâmetros:**
    *   `file` (MultipartFile): O arquivo Excel (.xlsx).
    *   `ano` (Integer): O ano de referência dos dados (ex: 2026).
*   **Descrição:** Processa a planilha, limpa os dados antigos do mesmo ano e salva os novos registros.

### 2. Listagem Geral
*   **Endpoint:** `GET /determinantes`
*   **Descrição:** Retorna todos os registros salvos no banco de dados com todos os campos.

### 3. Consultas Segmentadas (Blocos)
Estes endpoints utilizam **DTOs otimizados** para retornar apenas os campos relevantes de cada categoria.

**Listagem Geral por Bloco:**
| Endpoint | Bloco | 
| :--- | :--- |
| `GET /determinantes/agua` | **Água** |
| `GET /determinantes/tratamento` | **Tratamento** |
| `GET /determinantes/escoamento` | **Saneamento** |
| `GET /determinantes/lixo` | **Lixo** |
| `GET /determinantes/renda` | **Renda** |
| `GET /determinantes/educacao` | **Educação** |

### 4. Consultas Avançadas (Filtros e Agregações)
Você pode filtrar dados de uma UBS específica ou ver o total acumulado de um bairro (agregação).

**Busca por UBS (Filtrada por nome):**
*   `GET /determinantes/{bloco}/ubs/{nome}`
*   *Exemplo:* `GET /determinantes/agua/ubs/Conquista`

**Agregação por Bairro (Soma de todas as UBS do bairro):**
*   `GET /determinantes/{bloco}/bairro/{nome}`
*   *Exemplo:* `GET /determinantes/renda/bairro/Abolicao`
*   *Descrição:* Este endpoint soma os valores de todas as UBS que pertencem ao bairro informado, retornando um consolidado por ano.

---

## Estrutura do Projeto
*   **Entidades:** `Determinantes.java` mapeia a tabela principal.
*   **DTOs:** Localizados em `Domain.DTOs`, garantem a integridade dos dados na saída da API.
*   **Frontend de teste de requisições:** Localizado em `src/main/resources/static/index.html`, utiliza Javascript puro para consumir a API.

---
PET SUS - 2026