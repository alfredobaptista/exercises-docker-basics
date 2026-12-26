# Começa a partir da imagem oficial do Ubuntu 24.04
FROM ubuntu:24.04

# Define o diretório de trabalho dentro do contêiner
WORKDIR /usr/src/app

# Atualiza os pacotes e instala o curl (limpando o cache do apt para manter a imagem leve)
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

# Copia o arquivo de script da sua máquina para dentro da imagem
COPY script.sh .

# Executa o script automaticamente quando o contêiner iniciar
#CMD ["./script.sh"]
ENTRYPOINT [ "./script.sh" ]
