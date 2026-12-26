# Usa a imagem oficial do Go 1.16
FROM golang:1.16

# Define o diretório de trabalho dentro do contêiner
WORKDIR /usr/src/app

COPY go.mod go.sum ./
RUN go mod download

# Copia o restante do código-fonte do backend para dentro do contêiner
COPY . .

# Compila o projeto, gerando o binário chamado "server"
RUN go build

# Executa os testes automatizados (se algum teste falhar, o docker build para)
RUN go test ./...

# Documenta a porta 8080 usada pelo backend
EXPOSE 8080

# Inicia o servidor compilado
CMD ["./server"]
