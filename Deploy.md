* O build da aplicação é realizado via maven, com o comando `mvn clean package`.
* Ao realizar o build, por padrão será criado um arquivo `.jar`.
* É possível passar parâmetros para as configurações da aplicação via variáveis de ambiente. Exemplo:
    * `java -jar -DFORUM_DATABASE_URL=DATABASE:h2:mem:alura-forum`
                `-DFORUM_DATABASE_USERNAME=sa`
                `-DFORUM_DATABASE_PASSWORD=`
                `-DFORUM_JWT_SECRET=123456 forum.jar`
* É possível alterar o build para criar um arquivo `.war`, para deploy em servidores de aplicações.