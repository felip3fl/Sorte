<h3 align="center"> <img src="https://github.com/felip3fl/FL_PERDU/assets/20684484/f074b59a-a248-4bd3-af2d-330062cbd3ab" width="160px" align="center" ><BR><BR>SORTE
<BR><BR>
<img src="https://img.shields.io/badge/STATUS-EM%20DESENVOLVIMENTO-ff265c">
<img src="https://img.shields.io/badge/PROJECT%20VERSION-1.0.0-ff262f">
<BR><BR>
</h3>

## 📃 Descrição do projeto

<p align="justify">
Projeto desenvolvido em C# utilizando .NET 8 e ASP.NET Core, com o objetivo de disponibilizar informações de resultados da Lotofácil por meio de uma API REST. A aplicação utiliza arquivos Excel como fonte de dados, permitindo carregar os resultados dos concursos e consultar os números sorteados.
</p>



<BR>

## :hammer: Funcionalidades do projeto

- `Funcionalidade 1`: Disponibilização de uma API REST para consulta dos resultados da Lotofácil.
- `Funcionalidade 2`: Consulta da lista de resultados dos concursos da Lotofácil.
- `Funcionalidade 3`: Consulta dos concursos que possuem determinado número sorteado, utilizando o parâmetro `number`.

<BR>

## 📁 Acesso ao projeto

Todo o código-fonte se encontra na pasta **API**, organizada em três projetos:

- **Sorte**: API desenvolvida com ASP.NET Core, responsável pelos endpoints HTTP e pela configuração da aplicação.
- **Business**: Camada responsável pelas regras de negócio, interfaces e modelos utilizados no processamento dos resultados.
- **OfficeFile**: Camada de infraestrutura responsável pela leitura dos arquivos Excel utilizando a biblioteca ExcelDataReader.

A pasta **Material** contém a planilha Excel utilizada como fonte de dados dos resultados da Lotofácil.

<BR>

## 🛠️ Abrir e rodar o projeto

1. Instale o **Visual Studio 2022**.
2. Instale o **.NET 8 SDK**.
3. Abra a solução `Sorte.sln`, localizada na pasta `API`.
4. Configure o caminho do arquivo Excel utilizado para carregar os resultados da Lotofácil.
5. Configure a injeção de dependência dos serviços necessários no arquivo `Program.cs`.
6. Compile e execute o projeto utilizando o Visual Studio 2022.

A API disponibiliza os seguintes endpoints:

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/Lotofacil` | Retorna os resultados dos concursos da Lotofácil. |
| GET | `/Lotofacil/GetByNumber?number=10` | Retorna os concursos que possuem o número informado entre os números sorteados. |

Durante a execução em ambiente de desenvolvimento, a documentação Swagger é disponibilizada para consulta dos endpoints.

<BR>  

## ✔️ Técnicas e tecnologias utilizadas
<p align="justify">
<img width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg">
&nbsp;&nbsp;<img width="80"  src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dotnetcore/dotnetcore-original.svg">
&nbsp;&nbsp;<img width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg">
&nbsp;&nbsp;<img width="80"  src="https://raw.githubusercontent.com/felip3fl/felip3fl/1a6a66b6a143aab342cf2df18f56d8c1c7e6c8fb/Material/Icon/visual-studio.svg">
&nbsp;&nbsp;<img width="80" src="https://raw.githubusercontent.com/felip3fl/felip3fl/1a6a66b6a143aab342cf2df18f56d8c1c7e6c8fb/Material/Icon/vscode.svg">
&nbsp;&nbsp;<img width="80"  src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg">
</p>

- ``C#``
- ``.NET 8``
- ``ASP.NET Core Web API``
- ``ExcelDataReader 3.6.0``
- ``Swagger / OpenAPI``
- ``Visual Studio 2022``
- ``Git``
- ``Paradigma de orientação a objetos``
- ``Arquitetura em camadas``

<BR>  

## Autor

| [<img src="https://github.com/felip3fl/felip3fl/blob/main/Material/Nick/nick1.jpg?raw=true" width=115><br><sub>Felipe Lima</sub>](https://github.com/felip3fl) | 
| :---: 

<BR>
  
## Licença

Todos os direitos reservados. O autor permite apenas a visualização do código, sendo proibida qualquer utilização do mesmo, no todo ou em parte.
<i><h6>Todos os direitos reservados. O autor permite apenas a visualização do código, sendo proibida qualquer utilização do mesmo, no todo ou em parte.</h6></i>
