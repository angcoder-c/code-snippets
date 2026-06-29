# Code Snippets Database

> Proceso de normalización

```plaintext
Snippet(id, title, description, code, language, complexity, group_id, group_name, group_slug, group_parent_id, tags[], tag_name, tag_slug, user_id, username, email, password_hash, provider, avatar_url)
```

## 1NF

```
Snippet (id, user_id fk, group_id fk nullable, title, description nullable, code, language, complexity, is_public, created_at, updated_at)
```

```
Group (id, user_id fk, parent_id fk nullable, name, slug, is_public, created_at, updated_at)
```

```
# reutilizar la tabla de better auth
user (id, name, email, emailVerified, image, createdAt, updatedAt)
```

```
Tag (id, name, slug)
```

```
SnippetTag (snippet_id fk, tag_id fk)
```

## 2NF

Todos las dependencias funcionales dependen completamente de la llave primaria. ✅

## 3NF

Todos los atributos no clave dependen de la llave primaria, y no de otros atributos no clave. ✅


> Definición de tablas

- `user`: tabla requerida por better auth.

| Campo         | Tipo      | Restricciones     |
|:--------------|:----------|:------------------|
| id            | string    | PK                |
| name          | string    |                   |
| email         | string    | UNIQUE, NOT NULL  |
| emailVerified | boolean   | NOT NULL          |
| image         | string    | nullable          |
| createdAt     | timestamp | NOT NULL          |
| updatedAt     | timestamp | NOT NULL          |

- `session`: tabla requerida por better auth.

| Campo     | Tipo      | Restricciones    |
|:----------|:----------|:-----------------|
| id        | string    | PK               |
| userId    | string    | FK → user.id     |
| token     | string    | UNIQUE, NOT NULL |
| expiresAt | timestamp | NOT NULL         |
| ipAddress | string    | nullable         |
| userAgent | string    | nullable         |
| createdAt | timestamp | NOT NULL         |
| updatedAt | timestamp | NOT NULL         |

- `account`: tabla requerida por better auth.

| Campo                | Tipo      | Restricciones |
|:---------------------|:----------|:--------------|
| id                   | string    | PK            |
| userId               | string    | FK → user.id  |
| accountId            | string    | NOT NULL      |
| providerId           | string    | NOT NULL      |
| accessToken          | string    | nullable      |
| refreshToken         | string    | nullable      |
| accessTokenExpiresAt | timestamp | nullable      |
| refreshTokenExpiresAt| timestamp | nullable      |
| scope                | string    | nullable      |
| idToken              | string    | nullable      |
| password             | string    | nullable      |
| createdAt            | timestamp | NOT NULL      |
| updatedAt            | timestamp | NOT NULL      |

- `verification`: tabla requerida por better auth.

| Campo      | Tipo      | Restricciones |
|:-----------|:----------|:--------------|
| id         | string    | PK            |
| identifier | string    | NOT NULL      |
| value      | string    | NOT NULL      |
| expiresAt  | timestamp | NOT NULL      |
| createdAt  | timestamp | NOT NULL      |
| updatedAt  | timestamp | NOT NULL      |

- `Group`: agrupador de snippets, soporta jerarquía con `parent_id`.

| Campo     | Tipo      | Restricciones              |
|:----------|:----------|:---------------------------|
| id        | string    | PK                         |
| userId    | string    | FK → user.id, NOT NULL     |
| parentId  | string    | FK → group.id, nullable    |
| name      | string    | NOT NULL                   |
| slug      | string    | UNIQUE, NOT NULL           |
| isPublic  | boolean   | NOT NULL, DEFAULT false    |
| createdAt | timestamp | NOT NULL                   |
| updatedAt | timestamp | NOT NULL                   |

- `Snippet`: modelo principal de un snippet de código.

| Campo       | Tipo      | Restricciones                            |
|:------------|:----------|:-----------------------------------------|
| id          | string    | PK                                       |
| userId      | string    | FK → user.id, NOT NULL                   |
| groupId     | string    | FK → group.id, nullable                  |
| title       | string    | NOT NULL                                 |
| description | string    | nullable                                 |
| code        | text      | NOT NULL                                 |
| language    | string    | NOT NULL                                 |
| complexity  | string    | CHECK IN ('low','medium','high')         |
| isPublic    | boolean   | NOT NULL, DEFAULT false                  |
| createdAt   | timestamp | NOT NULL                                 |
| updatedAt   | timestamp | NOT NULL                                 |

- `Tag`: etiquetas globales para categorizar snippets.

| Campo | Tipo   | Restricciones    |
|:------|:-------|:-----------------|
| id    | string | PK               |
| name  | string | NOT NULL         |
| slug  | string | UNIQUE, NOT NULL |

- `SnippetTag`: relación muchos a muchos entre `Snippet` y `Tag`.

| Campo     | Tipo   | Restricciones       |
|:----------|:-------|:--------------------|
| snippetId | string | PK, FK → snippet.id |
| tagId     | string | PK, FK → tag.id     |