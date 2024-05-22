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
    "error": None,
    "login": True,
    "user_id": USER_ID
}
```
Caso a senha ou e-mail não sejam correspondentes!
```json
{
    "error": "Email ou senha invalidos, tente novamente!",
    "login": False,
    "user_id": Null
}
```
Caso a rota for fora do método POST
```json
{
    "error": "Rota fora de POST",
    "login":False,
    "user_id": Null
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
    "error": None,
    "is_exist": False,
    "add_registered": True
}
```

Caso já possua as credenciais cadastradas!
```json
{
    "error": "Essas credenciais já estão cadastradas!",
    "is_exist": True,
    "add_registered": False
}
```

Caso a rota for fora do método POST
```json
{
    "error": "Rota fora de POST",
    "is_exist": True,
    "add_registered": False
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
  "lang_info": Null,
  "level_list": Null
}
```


***

# Exercies List
Rota exata: /exercises/<int:module_id>

> Entrada

```
Sem entrada apenas acesso a rota
```

> Saída **Bem Sucedida**
```json
{
  "error": null,
  "exercises_list": [
    {
      "description": "DDESCRIÇÃO",
      "id": 1,
      "name": "Questão 1",
      "type": "text_enunce"
    },
    {
      "description": "DESCRIÇÃO",
      "id": 2,
      "name": "Questão 2",
      "type": "text_enunce"
    }
  ],
  "module_info": {
    "create": "Mon, 20 May 2024 16:36:37 GMT",
    "description": "Descrição",
    "id": 1,
    "name": "1",
    "update": "Mon, 20 May 2024 16:37:30 GMT"
  }
}
```
> Saída **Mal Sucedida**
```json
{
  "error": ERRO,
  "exercises_list": [],
  "module_info": {}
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
  "exercise_info": {
    "correct_option": 2,
    "created_at": "Wed, 22 May 2024 01:08:38 GMT",
    "description": "Determine if it is TRUE or FALSE (Determine se é verdadeiro ou falso)\r\n\r\n[ 1 ] Rome is in Greece.\r\n[ 2 ] Italy is in Europe.\r\n[ 3 ] Egypt is in Africa.\r\n[ 4 ] The United Kingdom is in Asia.\r\n[ 5 ] Spain is in Europe.\r\n",
    "id": 1,
    "module_id": 1,
    "name": "Questão 1",
    "option1": "1 = False | 2 = False | 3 = False | 4 = True | 5 = True",
    "option2": "1 = False | 2 = True | 3 = True | 4 = False | 5 = True",
    "option3": "1 = False | 2 = True | 3 = True | 4 = False | 5 = False",
    "option4": "1 = True | 2 = True | 3 = True | 4 = True | 5 = True",
    "text_id": 1,
    "type": "text_enunce",
    "updated_at": "Wed, 22 May 2024 01:08:38 GMT"
  }
}
```
> Saída **Mal Sucedida**
```json
{
  "error": ERRO,
  "exercise_info": null
}
```

