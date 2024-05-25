# Login
> Entrada: 
```html
<input type="email" id="email" name="email" placeholder="name@example.com" maxlength="255" required>
```
```html
<input type="password" id="password" name="password" placeholder="Senha" maxlength="255" required>
```

> Saida

Caso seja nem sucedido!
```json
{
    "error": null,
    "login": True,
    "user_id": USER_ID
}
```
Caso a senha ou e-mail não sejam correspondentes!
```json
{
    "error": "Email ou senha invalidos, tente novamente!",
    "login": false,
    "user_id": null
}
```
Caso a rota for fora do método POST
```json
{
    "error": "Rota fora de POST",
    "login": false,
    "user_id": null
}
```

***

# Register

> Entrada

```html
<input type="text" id="fist_name" name="first_name" placeholder="Nome" maxlength="100" required>
input type="email" id="email" name="email" placeholder="name@example.com" maxlength="255" required>
<input type="password"  id="password" name="password" placeholder="Senha" maxlength="255" required>
```
> Saida

Caso a criação de conta seja bem sucedida!
```json
{
    "error": null,
    "is_exist": false,
    "add_registered": true
}
```

Caso já possua as credenciais cadastradas!
```json
{
    "error": "Essas credenciais já estão cadastradas!",
    "is_exist": true,
    "add_registered": false
}
```

Caso a rota for fora do método POST
```json
{
    "error": "Rota fora de POST",
    "is_exist": true,
    "add_registered": false
}
```


***


## User Page
Rota exata: /user/<id_user>
**Precisa estar logado para acessar essa rota!**

> Entrada

```
URL: HOST/user/<id_user>
```

> Saída
```python
{
    'name': user['name'],
    'last_name': user['last_name'],
    'email': user['email'],
    'date_of_birthday': user['date_of_birthday'],
    'gender': user['gender'],
    'phone': user['phone'],
    'address': user['address'],
    'country': user['country'],
    'user_registration_date': user['user_registration_date']
}
```

***

# Langs Page
Rota exata: /langs

> Entrada

```
Sem entrada apenas acesso a rota
```

> Saída **Bem Sucedida**
```json
{
  "error": null,
  "list_langs": [
    {
      "id": 1,
      "name": "english"
    }
  ]
}
```
> Saída **Mal Sucedida**
```json
{
  "error": ERRO,
  "list_langs": []
}
```

***

# Levels
Rota exata: /levels/<int:lang_id>

> Entrada

```
Sem entrada apenas acesso a rota
```

> Saída **Bem Sucedida**
```json
{
  "error": null,
  "lang_list": [
    {
      "id": 1,
      "name": "iniciante"
    },
    {
      "id": 2,
      "name": "intermediário"
    },
    {
      "id": 3,
      "name": "Avançado"
    }
  ],
  "lang_info": {
    "create": "Thu, 16 May 2024 01:28:43 GMT",
    "description": null,
    "id": 1,
    "name": "English",
    "update": "Thu, 16 May 2024 01:30:56 GMT"
  }
}
```
> Saída **Mal Sucedida**
```json
{
  "error": ERRO,
  "lang_info": null,
  "level_list": null
}
```


***

# Module List
Rota exata: /modules/<int:level_id>

> Entrada

```
Sem entrada apenas acesso a rota
```

> Saída **Bem Sucedida**
```json
{
  "error": null,
  "lang_info": {
    "create": "Mon, 20 May 2024 16:34:58 GMT",
    "description": "Descrição",
    "id": 1,
    "name": "Iniciante",
    "required_level": null,
    "update": "Mon, 20 May 2024 16:34:58 GMT"
  },
  "module_list": [
    {
      "id": 1,
      "name": "Módulo 1",
      "required_module": null
    },
    {
      "id": 2,
      "name": "Módulo 2",
      "required_module": 1
    },
    {
      "id": 3,
      "name": "Módulo 3",
      "required_module": 2
    },
    {
      "id": 4,
      "name": "Módulo 4",
      "required_module": 3
    },
    {
      "id": 5,
      "name": "Módulo 5",
      "required_module": 4
    },
    {
      "id": 6,
      "name": "Módulo 6",
      "required_module": 5
    }
  ]
}
```
> Saída **Mal Sucedida**
```json
{
  "error": null,
  "lang_info": {},
  "module_list": []
}
```

***

# Exercise Info
Rota exata: `/exercise/<int:exercise_id>`

**Entrada:**  
Sem entrada, apenas acesso à rota

**Saída Bem Sucedida:**
```json
{
  "error": null,
  "exercises_list": [
    {
      "description": "Determine if it is TRUE or FALSE (Determine se é verdadeiro ou falso)\r\n\r\n[ 1 ] Rome is in Greece.\r\n[ 2 ] Italy is in Europe.\r\n[ 3 ] Egypt is in Africa.\r\n[ 4 ] The United Kingdom is in Asia.\r\n[ 5 ] Spain is in Europe.\r\n",
      "id": 1,
      "name": "Questão 1",
      "required_exercise": null,
      "type": "text_enunce"
    },
    {
      "description": "Complete the sentences with the correct words (complete as sentenças com as palavras corretas)\r\n\r\nA) Greece is also in ____.\r\nB) Egypt is in ____.\r\nC) Syria and Arabia are in ____.\r\nD) Germany and Britain are in ____.",
      "id": 2,
      "name": "Questão 2",
      "required_exercise": 1,
      "type": "text_enunce"
    }
  ],
  "module_info": {
    "create": "Mon, 20 May 2024 16:36:37 GMT",
    "description": "Descrição",
    "id": 1,
    "name": "Módulo 1",
    "required_module": null,
    "update": "Fri, 24 May 2024 22:25:40 GMT"
  }
}
```
> Saída **Mal Sucedida**
```json
{
  "error": null,
  "exercises_list": [],
  "module_info": {}
}
```