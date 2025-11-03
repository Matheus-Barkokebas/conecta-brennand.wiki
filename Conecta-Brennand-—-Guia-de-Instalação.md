# 🧭 Guia Oficial de Instalação — Conecta Brennand

Bem-vindo(a) ao **guia oficial de instalação** do sistema **Conecta Brennand**!
Aqui você encontrará tudo o que precisa para configurar e executar o projeto localmente. 🚀

---

## 📚 Índice

1. [Clonando o Repositório](#-1-clonando-o-repositório)  
2. [Configuração do Banco de Dados](#-2-configuração-do-banco-de-dados-postgresql)  
3. [Configuração do Java](#-3-configuração-do-java)  
   - [Instalar a JDK](#-instalar-a-jdk)  
   - [Instalar o Eclipse](#-instalar-o-eclipse)  
   - [Instalar o Lombok](#-instalar-o-lombok)  
   - [Instalar o Spring Tools (STS)](#-instalar-o-spring-tools-sts)  
4. [Configuração do Flyway](#-4-configurando-o-flyway)  
5. [Importando o Projeto no Eclipse](#-5-importando-o-projeto-no-eclipse)  
6. [Configuração das Credenciais do Banco](#-6-configurando-as-credenciais-do-banco)  
7. [Executando Migrações do Flyway](#-7-rodando-as-migrações-do-flyway)  
8. [Executando o Projeto](#-8-executando-o-projeto)  
9. [Configurando o Frontend Angular](#-10-configurando-o-frontend-angular)
10. [Finalizando](#-9-finalizando)  

---

## 📦 1. Clonando o Repositório

Fala pessoal, sejam bem-vindos ao tutorial para desfrutarem um pouco do nosso sistema **Conecta Brennand**!

Antes de tudo, clone o repositório:

```bash
git clone https://github.com/Matheus-Barkokebas/conecta-brennand
```

---

## 🗄️ 2. Configuração do Banco de Dados (PostgreSQL)

O banco de dados utilizado é o **PostgreSQL**.
Caso ainda não tenha instalado, siga este vídeo-tutorial:

🎥 [[Instalar e configurar PostgreSQL no Windows](https://www.youtube.com/watch?v=UbX-2Xud1JA)]

Durante a instalação:

* Defina a senha do usuário **postgres** como `123456` (para simplificar as configurações seguintes).

Agora que temos o PostgreSQL instalado, vamos criar o banco do projeto — mesmo não sendo estritamente necessário por causa do **Flyway** (que explicaremos adiante).

Mas para entender 100% do que está acontecendo, faremos isso manualmente:

1. Abra o **pgAdmin** ou outro gerenciador.
2. Clique em **Criar Banco de Dados** e nomeie como:

   ```
   conectaBrenannd
   ```
3. Use o usuário `postgres` e a senha `123456`.

> 💡 *Mas por que não configuramos as tabelas e relações do sistema?*
> O **Flyway** fará isso automaticamente quando executarmos as migrações!

---

## ☕ 3. Configuração do Java

### 🔹 Instalar a JDK

Primeiro, precisamos instalar a **JDK 21 (Java Development Kit)**.

Baixe no link oficial da Oracle:
🔗 [[Download da JDK 21 (Oracle)](https://www.oracle.com/br/java/technologies/downloads/)]

> Recomendado: baixe o instalador `.msi`, pois ele já configura as variáveis de ambiente automaticamente.

---

### 🔹 Instalar o Eclipse

Nosso projeto foi desenvolvido no **Eclipse IDE**, então recomendamos usar o mesmo ambiente.

📺 [[Tutorial de Instalação do Eclipse](https://www.youtube.com/watch?v=o91uQ7nMHxU)]

---

### 🔹 Instalar o Lombok

O **Lombok** ajuda a economizar tempo e código, evitando a criação manual de *getters*, *setters* e *construtores*.

Para instalar:

* 🔽 [[Download do Lombok](https://projectlombok.org/download)]
* ⚙️ [[Guia de Configuração no Eclipse](https://projectlombok.org/setup/eclipse)]

---

### 🔹 Instalar o Spring Tools (STS)

Agora, vamos configurar o **Spring Tools** no Eclipse.
Baixe a versão `4.32.1.RELEASE`.

**Passo a passo:**

1. Clique em **Help** na barra superior do Eclipse.
2. Vá até **Eclipse Marketplace**.
3. Pesquise por **Spring Tools (aka Spring Tool Suite)**.
4. Instale a versão indicada e aceite todos os termos.

---

## 🧭 4. Configurando o Flyway

O **Flyway** é responsável por criar automaticamente as tabelas e relacionamentos no banco de dados.

Para configurar:

* Acesse o guia oficial:
  📘 [[Flyway CLI — Configuração e Uso](https://github.com/Matheus-Barkokebas/conecta-brennand/wiki/Flyway-CLI-%E2%80%90-Configura%C3%A7%C3%A3o-e-Uso)]

Basta seguir as instruções de download e instalação.
Não é necessário se preocupar com os detalhes extras — apenas baixe e configure conforme o tutorial.

---

## ⚙️ 5. Importando o Projeto no Eclipse

Agora que tudo está pronto, vamos importar o projeto:

1. No Eclipse, clique em **File → Import...**
2. Selecione **Maven → Existing Maven Project**
3. Localize a pasta do projeto `conectaBrenannd-api`
4. Clique em **Finish**

Após isso, atualize as dependências do Maven:

```bash
Botão direito no projeto → Maven → Update Project
```

---

## 🔑 6. Configurando as Credenciais do Banco

Antes de rodar o projeto, precisamos ajustar duas configurações principais:
`application.properties` e `flyway.conf`.

Esses arquivos garantem que o projeto consiga se conectar ao banco.

Se você seguiu as instruções e usou a senha `123456`, **não precisa alterar nada**.
Mas caso tenha definido outra senha, atualize os arquivos abaixo:

### 🧩 application.properties

```properties
spring.datasource.password=123456
```

### 🧩 flyway.conf

```properties
flyway.password=123456
```

Troque o valor da senha caso tenha utilizado algo diferente.

---

## 🧱 7. Rodando as Migrações do Flyway

Com o Flyway configurado, chegou a hora de criar as tabelas e dados iniciais do banco!

Abra o terminal na pasta do backend (`conectaBrenannd-api`) e execute:

```bash
flyway migrate
flyway info
```

Esses comandos:

* Executam as migrações que criam o esquema e as tabelas do banco.
* Exibem o status e o histórico das migrações aplicadas.

Se tudo correr bem, o banco estará configurado automaticamente! 🎉

---

## ▶️ 8. Executando o Projeto

Com tudo pronto, vamos rodar o backend no Eclipse:

1. Clique com o botão direito no projeto.
2. Vá em **Run As → Spring Boot App**.
3. O servidor será iniciado e o backend estará rodando!

Você deve ver algo semelhante no console:

```
Tomcat started on port(s): 8080
Started ConectaBrenanndApiApplication in X seconds
```

---

## 💻 9. Configurando o Frontend Angular

Agora chegou a parte do **frontend**! 🌐
O projeto **Conecta Brennand Web** foi desenvolvido com **Angular**, e aqui vai o passo a passo:

### 1️⃣ Instalar o Node.js

Caso ainda não tenha o Node.js instalado, siga o vídeo abaixo:
🎥 [[Como instalar o Node.js no Windows](https://www.youtube.com/watch?v=65gksI59EIY&t=61s)]

Durante a instalação, utilize a versão recomendada:
**Versão: 20.13.0**

---

### 2️⃣ Instalar o Angular CLI

Com o Node instalado, precisamos baixar o CLI do Angular (Command Line Interface).

No terminal, execute:

```bash
npm install -g @angular/cli@19.1.5
```

Isso instalará a ferramenta globalmente no seu sistema, permitindo rodar e criar projetos Angular.

---

### 3️⃣ Instalar Dependências do Projeto

Agora, abra o terminal na pasta do **frontend** e instale todas as dependências necessárias:

```bash
npm install
```

Esse comando fará o download automático de todas as bibliotecas e módulos do Angular utilizados no projeto.

---

### 4️⃣ Executar o Projeto

Tudo pronto! 🚀
Agora, basta rodar o projeto com o comando:

```bash
npm start
```

Quando a compilação terminar, o terminal exibirá um link semelhante a:

```
http://localhost:4200/
```

Abra esse link no navegador e desfrute do **Conecta Brennand** em funcionamento!

---

## ✅ 10. Finalizando

Parabéns! 🙌
Você acabou de configurar e executar com sucesso o **Conecta Brennand**!

Agora é só explorar o sistema, testar os endpoints e aproveitar toda a funcionalidade do projeto.

---

<p align="center">
  <sub>Desenvolvido com 💙 pela equipe Conecta Brennand</sub><br>
  <sub>© 2025 — Todos os direitos reservados</sub>
</p>