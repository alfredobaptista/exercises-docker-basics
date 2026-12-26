# Usa o Ubuntu como imagem base
FROM ubuntu:24.04

# Define a pasta de trabalho dentro do contêiner
WORKDIR /usr/src/app

# Instala o curl e adiciona o repositório do Node.js (v16.x conforme o README), instalando o nodejs em seguida
RUN apt-get update && apt-get install -y curl && \
    curl -sL https://deb.nodesource.com/setup_16.x | bash && \
    apt-get install -y nodejs

# Copia os arquivos de dependências primeiro para aproveitar o cache do Docker
COPY package*.json ./

# Instala as dependências do projeto
RUN npm install

# Instala a ferramenta 'serve' globalmente para servir os arquivos estáticos
RUN npm install -g serve

# Copia o restante do código-fonte do projeto para dentro do contêiner
COPY . .

# Gera os arquivos estáticos de produção na pasta 'build'
RUN npm run build

# Documenta a porta 5001 usada pelo servidor
EXPOSE 5001

# Inicia o servidor estático na porta 5001 apontando para a pasta 'build'
CMD ["serve", "-s", "-l", "5001", "build"]
