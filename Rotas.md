# Login
> Entrada: 
```
<input type="email" id="email" name="email" placeholder="name@example.com" maxlength="255" required>
```
```
<input type="password" id="password" name="password" placeholder="Senha" maxlength="255" required>
```

> Saida

Caso seja nem sucedido!
```
{
    "error": None,
    "login": True,
    "user_id": USER_ID
}
```
Caso a senha ou e-mail não sejam correspondentes!
```
{
    "error": "Email ou senha invalidos, tente novamente!",
    "login": False,
    "user_id": Null
}
```
Caso a rota for fora do método POST
```
{
    "error": "Rota fora de POST",
    "login":False,
    "user_id": Null
}
```

***

# Register

> Entrada

```
<input type="text" id="fist_name" name="first_name" placeholder="Nome" maxlength="100" required>
<input type="text" id="last_name" name="last_name" placeholder="Sobrenome" maxlength="100" required>
input type="email" id="email" name="email" placeholder="name@example.com" maxlength="255" required>
<input type="password"  id="password" name="password" placeholder="Senha" maxlength="255" required>
```
> Saida

Caso a criação de conta seja bem sucedida!
```
{
    "error": None,
    "is_exist": False,
    "add_registered": True
}
```

Caso já possua as credenciais cadastradas!
```
{
    "error": "Essas credenciais já estão cadastradas!",
    "is_exist": True,
    "add_registered": False
}
```

Caso a rota for fora do método POST
```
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
```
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


## User Page
Rota exata: /user/<id_user>
**Precisa estar logado para acessar essa rota!**

> Entrada

```
URL: HOST/user/<id_user>
```

> Saída
```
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
```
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
```
{
  "error": ERRO,
  "list_langs": []
}
```

***

# Lang Info Page
Rota exata: /lang/<int:lang_id>/

> Entrada

```
Um número inteiro na rota "/lang/<int:lang_id>/"
```

> Saída **Bem Sucedida**
```
{
  "error": null,
  "langs_info": {
    "create": "Thu, 16 May 2024 01:26:28 GMT",
    "description": "Descrição",
    "id": 1,
    "name": "english",
    "update": "Thu, 16 May 2024 01:26:28 GMT"
  }
}
```
> Saída **Mal Sucedida**
```
{
  "error": ERRO,
  "langs_info": {}
}
```

***

# Modules
Rota exata: /modules/<int:lang_id>

> Entrada

```
Sem entrada apenas acesso a rota
```

> Saída **Bem Sucedida**
```
{
  "error": null,
  "lang_info": {
    "description": "Descrição aqui",
    "id": 1,
    "name": "english"
  },
  "module_list": [
    {
      "id": 1,
      "name": "Módulo 1"
    },
    {
      "id": 2,
      "name": "Módulo 2"
    }
  ]
}
```
> Saída **Mal Sucedida**
```
{
  "error": ERRO,
  "lang_info": Null,
  "module_list": Null
}
```

***

# Levels
Rota exata: /levels/<int:modules_id>

> Entrada

```
Sem entrada apenas acesso a rota
```

> Saída **Bem Sucedida**
```
{
  "error": null,
  "level_list": [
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
  "module_info": {
    "create": "Thu, 16 May 2024 01:28:43 GMT",
    "description": null,
    "id": 1,
    "name": "Módulo 1",
    "update": "Thu, 16 May 2024 01:30:56 GMT"
  }
}
```
> Saída **Mal Sucedida**
```
{
  "error": ERRO,
  "module_info": Null,
  "level_list": Null
}
```



