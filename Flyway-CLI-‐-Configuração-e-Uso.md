
---

# Flyway CLI - Configuração e Uso

Use o Flyway CLI para versionar e gerenciar migrações de banco **sem depender de Spring Boot ou Maven**.

---

## 1. Download

* Site oficial: [https://flywaydb.org/download](https://flywaydb.org/download)
* Baixe a versão **Community** e descompacte, ex: `C:\flyway`.

---

## 2. Configuração (`flyway.conf`)

```properties
flyway.url=jdbc:postgresql://localhost:5432/conectaBrenannd
flyway.user=postgres
flyway.password=123456
flyway.locations=filesystem:C:/Users/mathe/dev/projetos/conecta-brenannd/conectaBrenannd-api/src/main/resources/db/migration
flyway.baselineOnMigrate=true
```

> `baselineOnMigrate=true` inicializa o histórico em bancos já existentes.

---

## 3. Scripts de Migração

* Pasta: `db/migration`
* Padrão de nomenclatura:

```
V1__init.sql
V2__add_table_usuario.sql
```

Exemplo (`V1__init.sql`):

```sql
CREATE TABLE usuario (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);
```

---

## 4. Executando Migrações

No terminal, dentro da pasta do Flyway:

```bash
flyway -configFiles=flyway.conf migrate
```

---

## 5. Comandos Úteis

```bash
flyway -configFiles=flyway.conf info      # Ver status
flyway -configFiles=flyway.conf baseline  # Criar baseline
flyway -configFiles=flyway.conf migrate   # Aplicar migrações
```

---

💡 **Dicas**

* Versione todos os scripts no repositório.
* Não altere scripts já aplicados em produção; crie novas versões.
* Para bancos novos, `baselineOnMigrate` não é necessário.

---
