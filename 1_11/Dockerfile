# Define a imagem base: um ambiente Linux já configurado com o Java 8 (JDK da Amazon)
FROM amazoncorretto:8

# Cria a pasta /usr/src/app dentro do contêiner e a define como diretório de trabalho padrão
WORKDIR /usr/src/app

# Copia todos os arquivos do projeto da pasta atual do seu PC (.) para /usr/src/app no contêiner (.)
COPY . .

# Compila o código Java usando o Maven Wrapper durante a criação da imagem, gerando o arquivo .jar
RUN ./mvnw package

# Documenta que a aplicação dentro do contêiner utiliza a porta 8080 para receber conexões
EXPOSE 8080

# Define o comando final que inicia o servidor Spring Boot assim que o contêiner for ligado
CMD ["java", "-jar", "./target/docker-example-1.1.3.jar"]
